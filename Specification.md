# ChunkL Language Specification

ChunkL (`.chunkl`) is a domain-specific language used in GBX.NET to describe the binary serialization structure of GBX (GameBox) classes and their chunks. Each `.chunkl` file corresponds to one engine class and declares how its chunks and archive types are read from or written to a GBX binary stream.

---

## Table of Contents

1. [File Structure](#1-file-structure)
2. [Class Header](#2-class-header)
3. [Chunk Declarations](#3-chunk-declarations)
4. [Chunk Attributes](#4-chunk-attributes)
5. [Game Version Qualifiers](#5-game-version-qualifiers)
6. [Field Declarations](#6-field-declarations)
7. [Type System](#7-type-system)
8. [Nullable and Array Types](#8-nullable-and-array-types)
9. [Version Blocks](#9-version-blocks)
10. [Control Flow](#10-control-flow)
11. [Enum Declarations](#11-enum-declarations)
12. [Archive Declarations](#12-archive-declarations)
13. [Assignment and Default Values](#13-assignment-and-default-values)
14. [Comments](#14-comments)
15. [Full File Example](#15-full-file-example)

---

## 1. File Structure

A `.chunkl` file consists of, in order:

1. A **class header** (first line of the file)
2. Optional **class modifiers** (lines starting with `- `)
3. One or more **chunk declarations** (lines starting with `0x`)
4. Optional **archive declarations** (lines starting with `archive `)
5. Optional **enum declarations** (lines starting with `enum `)

There is no required ordering constraint between archive and enum declarations, but they typically appear after all chunk declarations.

```
ClassName 0xCLASSID000 [// optional doc comment]
- inherits: ParentClassName
- abstract

0xAAA [game_list] // chunk description
 field declarations...

archive ArchiveName
 field declarations...

enum EnumName
 Value1
 Value2
```

---

## 2. Class Header

The first non-empty line of every `.chunkl` file is the **class header**:

```
ClassName 0xCLASSID000
```

- `ClassName` — The GBX engine class name (e.g., `CGameCtnChallenge`, `CPlugSolid2Model`).
- `0xCLASSID000` — The 32-bit class identifier in hexadecimal. The lower 12 bits are always `000` at the class level; individual chunks use the lower 12 bits as the chunk offset.

An optional inline doc comment may follow:

```
CGameCtnGhost 0x03092000 // A ghost.
CGameCtnBlock 0x03057000 // Block placed on a map.
```

### Class Modifiers

Immediately after the class header, one or more lines starting with `- ` may appear:

| Modifier | Meaning |
|---|---|
| `- inherits: ParentClass` | This class extends `ParentClass`. Inherits all of its chunks. |
| `- abstract` | This class is abstract and cannot be directly instantiated. |

Examples:
```
CGameCtnGhost 0x03092000
- inherits: CGameGhost

SMetaPtr 0x300E5000
- abstract
```

---

## 3. Chunk Declarations

Each chunk is declared by a **chunk header line** at the root indentation level (no leading space), followed by zero or more indented field declarations that describe the chunk's binary content.

```
0xAAA [game_list] // description
 field...
 field...
```

The chunk offset `0xAAA` is a 3-digit hex number. It forms the full chunk ID when combined with the class ID: e.g., for class `0x03043000`, chunk `0x01F` has full ID `0x0304301F`.

Chunks with a full 8-digit ID are also valid:
```
0x11001000 (base: 0x000)
```

An empty chunk body (no fields) is valid and means the chunk has no serializable data:
```
0x03A (skippable, ignore)
```

---

## 4. Chunk Attributes

Chunk attributes appear in parentheses immediately after the chunk offset, before the game version list:

```
0xHHH (attribute1, attribute2) [game_list] // comment
```

### Available Attributes

| Attribute | Meaning |
|---|---|
| `skippable` | The chunk can be skipped by the reader (has a leading size field in the binary). |
| `ignore` | The chunk is intentionally skipped/ignored entirely. |
| `header` | The chunk is part of the GBX header (not the body). |
| `header, struct: StructName` | Header chunk with a named struct for code generation. |
| `base: 0xHHH` | This chunk inherits all fields from the referenced chunk and adds more. The keyword `base` in the body calls the parent. |
| `skippable, base: 0xHHH` | Combined skippable + inheritance. |
| `demonstration` | Documents a known but usually unused code path; not generated into production code. |

Examples:
```
0x029 (skippable) [TMF, MP3, TMT, MP4, TM2020] // password
0x038 (skippable, ignore) [MP3, TMT, MP4, TM2020]
0x028 (base: 0x027) [TMU, TMF, MP3, TMT, MP4, TM2020] // old realtime thumbnail + comments
0x002 (header, struct: SHeaderTMDesc) [TM10.v3, TMF.v11, TM2020.v13] // description
0x015 (demonstration) [TM10] // flags+location, TM1.0
```

---

## 5. Game Version Qualifiers

A game version list, enclosed in square brackets `[...]`, specifies which game versions contain this chunk (or which versions it was observed in). It appears after attributes and before the inline comment.

```
0xHHH [TM10, TMPU, TMS, TMO, TMSX, TMNESWC, TMU, TMF, MP3, TMT, MP4, TM2020]
```

Known game identifiers:

| Identifier | Game |
|---|---|
| `TM10` | TrackMania 1.0 |
| `TMPU` | TrackMania Power Up! |
| `TMS` | TrackMania Sunrise |
| `TMO` | TrackMania Original |
| `TMSX` | TrackMania Sunrise eXtreme |
| `TMNESWC` | TrackMania Nations / Stadium World Cup |
| `TMU` | TrackMania United |
| `TMF` | TrackMania Forever |
| `MP3` | ManiaPlanet 3 |
| `TMT` | TrackMania Turbo |
| `MP4` | ManiaPlanet 4 |
| `TM2020` | TrackMania 2020 |
| `VSK5` | VirtualSkipper 5 |

A game identifier may be followed by `.vN` to indicate the minimum chunk version in that game:

```
0x003 (header, struct: SHeaderCommon) [TM10.v0, TMPU.v1, TMF.v5, MP3.v11, TM2020.v11] // common
```

This means: chunk `0x003` exists in all listed games; in `TM10` it starts at version 0, in `TMPU` at version 1, etc.

---

## 6. Field Declarations

Field declarations appear inside a chunk body or archive body, indented by one additional level relative to their container (one space per indentation level).

```
 type FieldName
 type FieldName = default_value
 type FieldName // comment
 type FieldName = default_value // comment
 type // anonymous field (no name)
 type (external)
 type FieldName (external)
 type FieldName (hex)
 type FieldName (version: N)
```

- **Named fields** have a name following the type.
- **Anonymous fields** have no name; their value is read but not exposed.
- `(external)` — The field is a reference to an external node/file (the value is a file path in the GBX body).
- `(hex)` — Hint: display the value as hexadecimal.
- `(version: N)` — Passes a version parameter to the field's reader (used with lists and arrays). `N` may be a constant, a variable, or an arithmetic expression.

### Special Keywords as Field Types

The following are special keywords that generate control flow rather than a data field:

| Keyword | Effect |
|---|---|
| `version` | Read/write a 32-bit chunk version integer. The version is stored and accessible as `Version` (or `v` inside archives). |
| `versionb` | Read/write a version encoded as a single byte. |
| `base` | Call the read/write method of the base chunk (when the chunk has a `base:` attribute). |
| `return` | Stop processing the current chunk/archive early (early return). |
| `throw` | Mark an unimplemented or unsupported section. Parsing will throw an exception. |
| `throw ExceptionType("message")` | Throw a specific exception with a message. |

---

## 7. Type System

### 7.1 Primitive Numeric Types

| ChunkL Type | Description | C# Equivalent |
|---|---|---|
| `bool` | Boolean (4-byte int, 0 or non-zero) | `bool` |
| `boolbyte` | Boolean encoded as single byte | `bool` |
| `booltext` | Boolean encoded as text | `bool` |
| `byte` / `uint8` | 8-bit unsigned integer | `byte` |
| `sbyte` / `int8` | 8-bit signed integer | `sbyte` |
| `short` / `int16` | 16-bit signed integer | `short` |
| `ushort` / `uint16` | 16-bit unsigned integer | `ushort` |
| `int` / `int32` | 32-bit signed integer | `int` |
| `uint` / `uint32` | 32-bit unsigned integer | `uint` |
| `long` / `int64` | 64-bit signed integer | `long` |
| `ulong` / `uint64` | 64-bit unsigned integer | `ulong` |
| `float` | 32-bit IEEE 754 float | `float` |
| `int128` | 128-bit signed integer | `Int128` |
| `uint128` | 128-bit unsigned integer | `UInt128` |
| `uint256` | 256-bit unsigned integer | `UInt256` |
| `optimizedint` | Compact/optimized integer encoding | `int` |
| `datauint` | Raw data read as unsigned 32-bit int | `uint` |
| `dataint` | Raw data read as signed 32-bit int | `int` |
| `dataulong` | Raw data read as unsigned 64-bit int | `ulong` |
| `datalong` | Raw data read as signed 64-bit int | `long` |

### 7.2 String Types

| ChunkL Type | Description | C# Equivalent |
|---|---|---|
| `string` | Length-prefixed UTF-8 string | `string` |
| `id` / `lookbackstring` | Lookback string (reference-counted, deduplicated in stream) | `string` |
| `ident` / `meta` | Identity — a composite of collection name, class ID, and ID string | `Ident` |
| `packdesc` / `fileref` | Package/file reference descriptor | `PackDesc` |

### 7.3 Math and Spatial Types

| ChunkL Type | Description | C# Equivalent |
|---|---|---|
| `vec2` | 2D float vector (x, y) | `Vec2` |
| `vec3` | 3D float vector (x, y, z) | `Vec3` |
| `vec3_6` | Compressed 3D float vector (6 bytes) | `Vec3` |
| `vec4` | 4D float vector (x, y, z, w) | `Vec4` |
| `int2` | 2D integer vector | `Int2` |
| `int3` | 3D integer vector | `Int3` |
| `int4` | 4D integer vector | `Int4` |
| `byte3` | 3-byte vector | `Byte3` |
| `quat` | Quaternion (x, y, z, w) | `Quat` |
| `iso4` | Isometric 4×3 transformation matrix (position + rotation) | `Iso4` |
| `mat3` | 3×3 rotation matrix | `Mat3` |
| `mat4` | 4×4 transformation matrix | `Mat4` |
| `box` / `boxaligned` | Axis-aligned bounding box (two vec3 corners) | `BoxAligned` |
| `boxint3` | Integer axis-aligned bounding box | `BoxInt3` |
| `rect` | Rectangle (four floats) | `Rect` |
| `transquat` | Translation + quaternion | `TransQuat` |

### 7.4 Time Types

| ChunkL Type | Description | C# Equivalent |
|---|---|---|
| `timeint` / `timeint32` | Time stored as a 32-bit integer (milliseconds) | `TimeInt32` |
| `timefloat` / `timesingle` | Time stored as a 32-bit float (seconds) | `TimeSingle` |
| `timeofday` | Fraction of a day (float 0–1) | `TimeSpan` |

### 7.5 Date/Timestamp Types

| ChunkL Type | Description | C# Equivalent |
|---|---|---|
| `filetime` / `systemtime` | Windows FILETIME (64-bit 100-ns ticks since 1601) | `DateTime` |
| `unixtime` | Unix epoch timestamp | `DateTimeOffset` |

### 7.6 Raw Data Types

| ChunkL Type | Description |
|---|---|
| `data` | Raw byte array with a leading length prefix |
| `data[N]` | Raw byte array of exactly `N` bytes (fixed size, no length prefix) |

Examples: `data[20]`, `data[32]`, `data[88]`.

### 7.7 Enum-Typed Fields

A numeric type (`byte`, `int`, etc.) may be annotated with an enum name using angle brackets:

```
byte<Direction> Dir
int<PlayMode> Mode
int<EItemType> ItemType
```

This reads/writes the underlying numeric type and casts to the named enum. The enum must be declared in the same file.

Cross-class enum references use a dotted path:

```
byte<CPlugSurface.MaterialId> SurfacePhysicId
```

### 7.8 Node/Class Reference Types

Any GBX engine class name (`CMwNod`, `CPlugSolid2Model`, `CGameCtnChallenge`, etc.) is a valid type. The value is serialized as a node reference in the GBX body (inline or by reference).

```
CGameCtnMediaClip ClipIntro
CMwNod UndocumentedNode
CPlugBitmap BannerProfileFid (external)
```

---

## 8. Nullable and Array Types

### Nullable Types

Appending `?` to any type makes it nullable. A nullable value is preceded by a sentinel (typically `-1` for integers or a specific null-marker byte) indicating whether the value is present.

```
int? Respawns
timeint? RaceTime
bool? CarCanBeDirty
iso4? SpawnLocGround
CPlugGameSkin? Remapping (external)
```

### Array Types

Appending `[]` to a type declares a plain array. Arrays are typically length-prefixed with a 32-bit count field.

```
float[] Xs
vec3[] Checkpoints
int3[] Coords
transquat[] U03
```

Nullable element arrays: `[]` after `?` on the element type:
```
CMwNod?[] NadeoSkinFids (external)
```

### List Types

`list<T>` is an explicit count-prefixed list type. It generates a `List<T>` in C#:

```
list<CGameCtnMediaTrack> Tracks
list<BotPath> BotPaths
list<vec3> Path
list<packdesc> SkinPackDescs
```

A deprecated list (usually replaced by a newer mechanism) is marked with `_deprec`:

```
list<CGameCtnBlock*>_deprec Blocks
list<CGameCtnMediaTrack>_deprec Tracks
```

A class reference list using pointer syntax (for nodes that are stored as references rather than inlined):
```
list<CGameCtnBlock*>_deprec Blocks
```

### Versioned Arrays

An array or list declaration can receive a `(version: N)` parameter. `N` may be:

- A constant integer: `(version: 1)`
- A variable: `(version: Version)`
- An arithmetic expression: `(version: Version + 2)`, `(version: Version - 10)`
- A field of the enclosing node using dot notation: `(version: n.CustomBulletVersion)`

```
list<Key> Keys (version: 1)
list<Key> Keys (version: Version)
Checkpoint[] Checkpoints (version: 1)
UvAnim[] UvAnims (version: Version)
```

---

## 9. Version Blocks

A `version` (or `versionb`) field at the start of a chunk or archive body reads or writes a version number. Subsequent block conditions check this version to conditionally include fields.

### Version Condition Syntax

Version conditions are written at the field indentation level, followed by a block of fields at one deeper indentation level:

```
vN+   → if version >= N  (present in this version and later)
vN-   → if version <= N  (present in this version and earlier)
vN=   → if version == N  (present only in this exact version)
```

Example:
```
0x002 [TM10.v3, TMF.v11, TM2020.v13] // description
 versionb
 v2-
  ident MapInfo = empty
  string MapName = empty
 bool NeedUnlock
 v1+
  timeint? BronzeTime
  timeint? SilverTime
  v4+
   int Cost
   v5+
    bool IsLapRace
    v6+
     int<PlayMode> Mode
```

Version conditions nest: each block is active when **all** enclosing version conditions are satisfied simultaneously.

---

## 10. Control Flow

### `if` Statement

Conditional execution of a field block:

```
if condition
 field...
 field...
```

**Condition syntax** supports:
- Equality: `==`, `!=`
- Comparison: `>`, `<`, `>=`, `<=`
- Logical: `&&`, `||`, `!`
- Bit masking: `(Flags & mask) != 0`, `((Flags >> 26) & 1) == 0`
- Cast: `(int)EnumVar == 1`
- Null check: `FieldName == null`, `FieldName != null`
- Empty string check: `FieldName == ""`, `FieldName == null || FieldName == ""`
- Enum value: `EnumType::Value` (e.g., `EItemType::Ornament`)
- Boolean field: `if HasBadges`, `if !IsUsingGameMaterial`

Examples:
```
if HasBadges
 SBadge Badge
if !IsUsingGameMaterial
 id Link
if (Flags & (1 << 15)) != 0
 id Author
 CGameCtnBlockSkin Skin
if ItemType != EItemType::Ornament
 int SlotCost
if MaterialName == null || MaterialName == ""
 CPlugMaterialUserInst MaterialUserInst
if Version >= 1
 int AuthorVersion
```

### `return`

Terminates reading/writing of the current chunk or archive early:

```
 v5+
  CGameItemPlacementParam DefaultPlacement (external)
  return
 vec3[]
```

### `throw`

Marks an incomplete, unsupported, or deliberately unimplemented section. Encountering `throw` during parsing raises an exception with an optional message:

```
throw
throw NotSupportedException("SOldIgs count > 0")
```

`throw` with no type or message uses a default `NotSupportedException`.

### `base`

Inside a chunk that has a `(base: 0xHHH)` attribute, `base` calls the parent chunk's read/write logic. It must appear at the correct indentation level within the chunk body:

```
0x028 (base: 0x027) [TMU, TMF, MP3, TMT, MP4, TM2020] // old realtime thumbnail + comments
 base
 string Comments
```

---

## 11. Enum Declarations

Enums are declared at the file root level (no indentation):

```
enum EnumName [// optional comment]
 ValueName1
 ValueName2
 ValueName3 = 18   // explicit integer value
```

- Enum names conventionally start with `E` (e.g., `EAxis`, `EItemType`) or use a descriptive name.
- Values are listed one per line, indented by one space.
- An explicit value `= N` may be assigned to any member; subsequent members auto-increment unless also given explicit values.
- Inline comments on values are supported.

Examples:
```
enum EAxis
 X
 Y
 Z

enum AnimEase
 Constant
 Linear
 QuadIn
 QuadOut
 ...
 BounceOut
 BounceInOut

enum ELayerType
 Geometry
 SubdivideSmooth
 Translation
 ...
 Light = 18

enum MapKind // The map's intended use.
 EndMarker
 Campaign
 Puzzle
 ...
```

---

## 12. Archive Declarations

Archives are inline, value-semantic serialization structures (similar to structs). They are declared at the file root level:

```
archive ArchiveName
 field declarations...
```

### Archive Inheritance

An archive may inherit from another archive using `(inherits: BaseName)`. The child body must call `base` to serialize inherited fields:

```
archive DerivedArchive (inherits: BaseArchive)
 base
 int AdditionalField
```

### Contextual Archives

The `(contextual)` modifier indicates the archive requires access to the enclosing class node during serialization (used when the archive's behavior depends on external state):

```
archive Layer (contextual)
 int Ver
 bool CrystalEnabled
 id LayerId

archive GeometryLayer (inherits: Layer, contextual)
 base
 int GeometryVersion
 Crystal Crystal
```

Archives that are both inherited and contextual combine both attributes:
```
archive ModifierLayer (inherits: Layer, contextual)
```

### IKey Interface Inheritance

Some archives inherit from `IKey`, marking them as keyframe types for use in animation lists:

```
archive Key (inherits: IKey)
 timefloat Time
 vec2 Position
 float Rotation
 vec2 Scale
 v1+
  float Opacity = 1

archive Event (inherits: IKey)
 timefloat Time
 ...
```

### Anonymous Archive

An `archive` with no name and no body acts as a structural anchor for a single-use inline struct:

```
archive
 id Name
 byte<Direction> Direction
 byte3 Coord
 v0=
  short Flags
 v1+
  int Flags
```

This is used when the class itself has an implicit archive format (e.g., `CGameCtnBlock`).

---

## 13. Assignment and Default Values

### Constant Field Values

A field declaration may include a default value using `= value`. This is the value written when writing, or the expected/initialized value when reading:

```
bool IsEnabled = true
bool Collidable = true
float Opacity = 1
float Depth = 0.5f
int DecalIntensity = 1
int3 ClipTriggerSize = (1, 1, 1)
version = 1
int = -1
ident MapInfo = empty
list<Material> Materials = empty
```

Special default values:
- `= empty` — Empty/null value for `ident`, `string`, `list<...>`.
- `= null` — Explicit null reference.
- `= true` / `= false` — Boolean literals.
- `= (x, y, z)` — Tuple for vector types (`int3`, `vec3`, etc.).
- Float literals may use the `f` suffix: `= 0.5f`.

### Computed Assignments

An assignment without a type keyword mutates an already-declared variable using an expression:

```
Flags = Flags & 0x1FFFF
Flags = Flags | 0x2000
MapCoordTarget = MapCoordOrigin
```

### Anonymous Numeric Value Assertion

When a field has no name and an `= N` default, it asserts the read value equals `N`:

```
int = 1
version = 2
```

---

## 14. Comments

ChunkL uses C-style single-line comments only (no block comments):

```
// This is a full-line comment
int FieldName // This is an inline trailing comment
```

Comments may appear:
- At the top level: `// comment`
- On chunk header lines: `0x002 // description`
- On chunk attribute lines: `0x002 (skippable) [TMF] // description`
- On field lines: `int Flags // bitmask`
- On enum value lines: ` Ornament // StaticObject`
- On archive/enum declarations: `archive SurfMaterial // surface material definition`
- Inside field blocks to annotate computed-assignment lines: `// Flags = Flags | 0x8000 (if Bucr3IsR)`

---

## 15. Full File Example

The following illustrates a typical `.chunkl` file combining most language features:

```
CGameCtnBlock 0x03057000 // Block placed on a map.

0x002 [TM10]
 ident BlockModel
 byte<Direction> Direction // Facing direction of the block.
 byte3 Coord              // Position in block coordinates.
 int Flags

archive
 id Name
 byte<Direction> Direction
 byte3 Coord
 v0=
  short Flags
 v1+
  int Flags
 if (Flags & (1 << 15)) != 0
  id Author
  CGameCtnBlockSkin Skin
 v2+
  if (Flags & (1 << 19)) != 0
   CPlugCharPhySpecialProperty PhyCharSpecialProperty
  if (Flags & (1 << 20)) != 0
   CGameWaypointSpecialProperty WaypointSpecialProperty
  if (Flags & (1 << 17)) != 0
   id DecalId
   int DecalIntensity = 1
   int DecalVariant = -1

archive SSquareCardEventIds
 int
 int
 ident[]

enum Direction
 North
 East
 South
 West
```

Another example showing version blocks, enums, and list fields:

```
CGameCtnMediaClip 0x03079000

0x00D [MP4.v0, TM2020.v1] // MP tracks
 version
 list<CGameCtnMediaTrack>_deprec Tracks
 string Name
 bool StopWhenLeave
 bool
 bool StopWhenRespawn
 string
 float
 int LocalPlayerClipEntIndex // = -1

0x00E (skippable) [TM2020]
 version
 int
```

Another example showing archive inheritance and contextual archives:

```
CPlugCrystal 0x09003000
- inherits: CPlugTreeGenerator

0x003 [MP4.v2, TM2020.v2] // materials
 version
 list<Material> Materials = empty

enum ELayerType
 Geometry
 SubdivideSmooth
 Translation
 Rotation
 Scale
 Mirror
 Light = 18

enum EAxis
 X
 Y
 Z

archive Material
 string MaterialName
 if MaterialName == null || MaterialName == ""
  CPlugMaterialUserInst MaterialUserInst

archive Layer (contextual)
 int Ver
 bool CrystalEnabled
 id LayerId
 string LayerName
 if Ver >= 1
  bool IsEnabled = true

archive GeometryLayer (inherits: Layer, contextual)
 base
 int GeometryVersion
 Crystal Crystal
 int[] U02
 if GeometryVersion >= 1
  bool IsVisible = true
  bool Collidable = true

archive TranslationLayer (inherits: ModifierLayer, contextual)
 base
 int TranslationVersion
 vec3 Translation

archive MirrorLayer (inherits: ModifierLayer, contextual)
 base
 int MirrorVersion
 int<EAxis> Axis
 float Distance
 bool Independently
```

---

## Appendix A: All Primitive Type Aliases

The following table summarises all known type aliases and their canonical forms:

| Alias(es) | Canonical C# type | Notes |
|---|---|---|
| `bool` | `bool` | 4-byte boolean |
| `boolbyte`, `booltext` | `bool` | Single-byte or text boolean |
| `byte`, `uint8` | `byte` | |
| `sbyte`, `int8` | `sbyte` | |
| `short`, `int16` | `short` | |
| `ushort`, `uint16` | `ushort` | |
| `int`, `int32` | `int` | |
| `uint`, `uint32` | `uint` | |
| `long`, `int64` | `long` | |
| `ulong`, `uint64` | `ulong` | |
| `float` | `float` | |
| `int128` | `Int128` | |
| `uint128` | `UInt128` | |
| `uint256` | `UInt256` | |
| `optimizedint` | `int` | Compact encoding |
| `datauint` | `uint` | Raw as uint |
| `dataint` | `int` | Raw as int |
| `dataulong` | `ulong` | Raw as ulong |
| `datalong` | `long` | Raw as long |
| `string` | `string` | Length-prefixed |
| `id`, `lookbackstring` | `string` | Lookback deduplicated |
| `ident`, `meta` | `Ident` | 3-part identity |
| `packdesc`, `fileref` | `PackDesc` | File reference |
| `vec2` | `Vec2` | |
| `vec3`, `vec3_6` | `Vec3` | `vec3_6` is 6-byte compressed |
| `vec4` | `Vec4` | |
| `int2` | `Int2` | |
| `int3` | `Int3` | |
| `int4` | `Int4` | |
| `byte3` | `Byte3` | |
| `quat` | `Quat` | |
| `iso4` | `Iso4` | 4×3 transform |
| `mat3` | `Mat3` | |
| `mat4` | `Mat4` | |
| `box`, `boxaligned` | `BoxAligned` | |
| `boxint3` | `BoxInt3` | |
| `rect` | `Rect` | |
| `transquat` | `TransQuat` | |
| `timeint`, `timeint32` | `TimeInt32` | ms as int |
| `timefloat`, `timesingle` | `TimeSingle` | s as float |
| `timeofday` | `TimeSpan` | Fraction of day |
| `filetime`, `systemtime` | `DateTime` | Windows timestamp |
| `unixtime` | `DateTimeOffset` | Unix timestamp |
| `data` | `byte[]` | Length-prefixed raw bytes |
| `data[N]` | `byte[]` | Fixed-length raw bytes |
| `CMwNod`, `node` | `CMwNod` | Generic node reference |

---

## Appendix B: Grammar Summary (EBNF)

```ebnf
file           = classHeader classModifier* chunkDef* (archiveDef | enumDef)* ;

classHeader    = identifier hexClassId comment? newline ;
hexClassId     = "0x" hexDigit{8} ;
classModifier  = "- inherits:" identifier newline
               | "- abstract" newline ;

chunkDef       = chunkHeader body? ;
chunkHeader    = hexOffset chunkAttrs? gameList? comment? newline ;
hexOffset      = "0x" hexDigit{3,8} ;
chunkAttrs     = "(" chunkAttr ("," chunkAttr)* ")" ;
chunkAttr      = "skippable" | "ignore" | "header" | "demonstration"
               | "header, struct:" identifier
               | "base:" hexOffset ;
gameList       = "[" gameId ("," gameId)* "]" ;
gameId         = identifier ("." "v" integer)? ;

body           = (indent member newline)+ ;
member         = versionBlock | ifBlock | fieldDecl | assignment | "return" | throwStmt | "base" ;

versionBlock   = "v" integer ("+" | "-" | "=") body ;
ifBlock        = "if" condition body ;

fieldDecl      = typeName identifier? fieldMod? defaultValue? comment?
               | "version" defaultValue?
               | "versionb" defaultValue? ;
fieldMod       = "(" "external" ")"
               | "(" "hex" ")"
               | "(" "version:" versionExpr ")" ;
defaultValue   = "=" literal | "=" identifier | "=" tupleVal ;
tupleVal       = "(" literal ("," literal)* ")" ;

typeName       = baseType nullable? array?
               | "list" "<" baseType ("*")? ">" ("_deprec")? ;
baseType       = primitiveType | enumTypedType | className ;
enumTypedType  = ("byte"|"int"|...) "<" qualifiedIdentifier ">" ;
nullable       = "?" ;
array          = "[]" ;

throwStmt      = "throw" (identifier "(" string ")")? comment? ;
assignment     = identifier "=" expression comment? ;

archiveDef     = "archive" identifier archiveProps? newline body? ;
archiveProps   = "(" "inherits:" identifier ("," archiveProp)* ")"
               | "(" "contextual" ")" ;

enumDef        = "enum" identifier comment? newline enumBody ;
enumBody       = (" " identifier ("=" integer)? comment? newline)+ ;

condition      = condExpr (("&&" | "||") condExpr)* ;
condExpr       = "!" condAtom | condAtom (relOp condAtom)? ;
condAtom       = identifier | "(" condition ")" | literal | "null" | enumRef ;
enumRef        = identifier "::" identifier ;
relOp          = "==" | "!=" | ">" | "<" | ">=" | "<=" ;
```

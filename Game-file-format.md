Game Builder Garage games are stored as individual files in the game's savedata. Game filenames follow the pattern `LgcTpbFile_MyGame[*].bin`, for user-created games, and `LgcTpbFile_Lesson[*].bin` for games created in tutorial mode. The `*` is the game's index, which begins at zero and increments for each game added -- `LgcTpbFile_MyGame[0].bin`, `LgcTpbFile_MyGame[1].bin`, etc.

There is space allocated for 64 user-created games and 8 tutorial games.

## Structure

GBG uses version 4 of Nintendo's proprietary [Binary YAML](https://zeldamods.org/wiki/BYML) (BYML) format, in little-endian byte order. This can be read using existing tools, such as Zeldamod's [byml2](https://github.com/zeldamods/byml-v2).

The YAML keys in these files are run through crc32 (in an attempt to obfuscate or minify them?), but luckily all of the original keys are known via reverse-engineering the game's executable. This documentation includes both the original key (e.g `mVersion.u32`), and the hashed key (e.g `79823569`), the latter of which is what you will find in the file.

### LgcTpbFile

The root node is a Hash node, which contains another Hash node inside it. The key for this node should match the crc32 hash of the filename without the extension, e.g `crc32('LgcTpbFile_MyGame[0]')` would be `a415a31a`. This node contains:

| Key | Hash Key | Node Type | Detail |
|:-|:-|:-|:-|
| `mVersion.u32` | `79823569` | `Uint32` | Format version, should always be `1` |
| `mFileHolder` | `adaf3055` | `Hash` | See [File Holder](#file-holder) |

### FileHolder

| Key | Hash Key | Node Type | Detail |
|:-|:-|:-|:-|
| `mFile` | `aa6902d3` | `Hash` | See [File](#file) |

### File

| Key | Hash Key | Node Type | Detail |
|:-|:-|:-|:-|
| `mEmpty.bool` | `b716818e` | `Bool` | Whether the game file is empty / unused |
| `mVersion.u32` | `79823569` | `Uint32` | Unknown, maybe game spec version? Only ever seen this as `25` |
| `mName.Str` | `6404e56c` | `String` | Game title |
| `mGameCode.Str` | `62f3087b` | `String` | Game ID |
| `mAuthorCode.Str` | `e2783c35` | `String` | Game author ID |
| `mAuthorName.Str` | `e4d0371` | `String` | Game author name - usually empty except in downloaded games |
| `mFavorite.bool` | `29a36d10` | `Bool` | Is the game favorited by the user |
| `mFileLock.bool` | `cc3bc69f` | `Bool` | Is the game locked by the user |
| `mDownload.bool` | `d2554f13` | `Bool` | Is the game downloaded |
| `mOriginCode.Str` | `1235b61b` | `String` | Game online ID - usually empty except in downloaded games |
| `mLastUniqueId.u32` | `d8e6683` | `Uint32` | ID of the last Nodon or Connection added |
| `mLang.Str` | `da75c3df` | `String` | Game locale - usually empty except in downloaded games |
| `mEditTime.CalendarTime` | `4aaddc4f` | `Array` | When the game was last edited, see [Timestamp](#timestamp) |
| `mCreateTime.CalendarTime` | `fcf9a281` | `Array` | When the game was originally created, see [Timestamp](#timestamp) |
| `mNodeNum.s32` | `f4e1a3f4` | `Int32` | Number of Nodon used |
| `mConnectionNum.s32` | `4f3aa598` | `Int32` | Number of Connections used |
| `mThumbnailImageJPG.Binary` | `4c0ff1a4` | `Binary` | JPEG thumbnail data (always padded to `0x00500000` bytes) |
| `mThumbnailImageByteSize.u32` | `c7d2cec` | `Uint32` | JPEG thumbnail data size without padding |
| `mShareCodeHistNum.s32` | `b2e9bf5a` | `Int32` | Number of previous online IDs for this game |
| `mShareCodeHist[].Str` | `62661e51` | `Array` | Array of `String` nodes, one for each previous online ID for this game |
| `mComment[]` | `e20a4a95` | `Array` | [String Entry](#string-entry) array for comment Nodon |
| `mCommentRigid[]` | `2eb62a0a` | `Array` | [String Entry](#string-entry) array for text Nodon |
| `mPalletColors` | `6efa44f5` | `Hash` | Favorite colors for the Texture editor, see [Texture Editor Palette](#texture-editor-palette) |
| `mTexture[]` | `cd9f2f3d` | `Array` | [Texture Entry](#texture-entry) array |
| `mNode[]` | `eff0b992` | `Array` | [Nodon Entry](#nodon-entry) array |
| `mConnection[]` | `d2a89f4c` | `Array` | [Connection Entry](#connection-entry) array |
| `mChangeFileKeyTo[]` | `d8d2c761` | `Array` | [String Entry](#string-entry) array, containing the Game Swap Nodon keys for other games |
| `mChangeFileKeyThisFile` | `f2357dbb` | `Hash` | [String Entry](#string-entry) containing the Game Swap Nodon key for this game |
| `mIsSideViewMode.bool` | `39ce726f` | `Bool` | Canvas view direction (top / side) |
| `mCanvasPos.V2f` | `cc66c4f6` | `Array` | Canvas view `[x, y]` position in the current view direction |
| `mCanvasScale.f32` | `83378fc0` | `Float` | Canvas zoom level |
| `mArmetRedFlashFrame.u32` | `7a4e3d68` | `Uint32` | Used for determining if a game may cause adverse effects for someone who suffers from photosensitivity |
| `mArmetRedFlashCount.u32` | `9fe2289c` | `Uint32` | ditto |
| `mArmetLuminanceFlashFrame.u32` | `b2276b2` | `Uint32` | ditto |
| `mArmetLuminanceFlashCount.u32` | `ee8e6346` | `Uint32` | ditto |

### Timestamp

| Index | Node Type | Detail |
|:-|:-|:-|
| `0` | `Uint32` | Year |
| `1` | `Int32` | Month |
| `2` | `Uint32` | Day |
| `3` | `Uint32` | Hours |
| `4` | `Uint32` | Minutes |
| `5` | `Uint32` | Seconds |

### String Entry

| Key | Hash Key | Node Type | Detail |
|:-|:-|:-|:-|
| `mUse.bool` | `d96ea34b` | `Bool` | Is string used |
| `mText.Str` | `73abc186` | `String` | String value |

### Texture Entry

| Key | Hash Key | Node Type | Detail |
|:-|:-|:-|:-|
| `mUse.bool` | `d96ea34b` | `Bool` | Is texture used |
| `mBinary.Binary` | `3c774805` | `Binary` | Texture data |

Texture data contains 64x64 8-bit pixels, each of which is an index into the texture palette:

The texture palette is listed here: https://gist.github.com/jaames/8137c0f9136db9cbdcf3145f95de8cca/edit

### Texture Editor Palette

This isn't the full palette, but the favorite colors that the user has selected in the texture editor:

| Key | Hash Key | Node Type | Detail |
|:-|:-|:-|:-|
| `mPalletColors[0].C4u8` | `4ea12842` | `Uint32` | |
| `mPalletColors[1].C4u8` | `e8d623f6` | `Uint32` | |
| `mPalletColors[2].C4u8` | `d93e396b` | `Uint32` | |
| `mPalletColors[3].C4u8` | `7f4932df` | `Uint32` | |
| `mPalletColors[4].C4u8` | `baee0c51` | `Uint32` | |
| `mPalletColors[5].C4u8` | `1c9907e5` | `Uint32` | |
| `mPalletColors[6].C4u8` | `2d711d78` | `Uint32` | |
| `mPalletColors[7].C4u8` | `8b0616cc` | `Uint32` | |
| `mPalletColors[8].C4u8` | `7d4e6625` | `Uint32` | |

### Connection Entry

| Key | Hash Key | Node Type | Detail |
|:-|:-|:-|:-|
| `mId.u32` | `1d833e74` | `Uint32` | Connection [Actor ID](#actor-id) |
| `mIdA.u32` | `27c2201a` | `Uint32` | Nodon A [Actor ID](#actor-id) with port |
| `mIdB.u32` | `60625aca` | `Uint32` | Nodon B [Actor ID](#actor-id) with port |

### Nodon Entry

| Key | Hash Key | Node Type | Detail |
|:-|:-|:-|:-|
| `mActorType.Enum` | `c97982da` | `String`| Nodon actor type, see [Actor Types](#actor-types) |
| `mId.u32` | `1d833e74` | `Uint32` | Nodon ID (see [Actor IDs](#actor-ids)) |
| `mPos.V2f` | `2bb4be37` | `Array` | Canvas `[x, y]` position |
| `mZ.f32` | `47003162` | `Float` | Canvas `z` position |
| `mScale.V2f` | `b0705703` | `Array` | Canvas `[x, y]` scale |
| `mScaleZ.f32` | `8dcc7ee1` | `Float` | Canvas `z` scale |
| `mRotate.f32` | `3a4d462d` | `Float` | Canvas rotation (in radians, anticlockwise) |
| `mOrder.s32` | `a6f9c289` | `Int32` | Canvas z-index |
| `mProperty` | `5c83d3bc` | `Hash` | See [Nodon Properties](#nodon-properties) |
| `mLock.bool` | `24a774b8` | `Bool`| is Nodon Locked |

On the editor canvas, every Nodon starts with a size of 2 x 2 x 2 units, and then mScale multiplies that

### Nodon Properties

Different Nodon types will uses these differently to store their settings

| Key | Hash Key | Node Type | Detail |
|:-|:-|:-|:-|
| `mS32[].s32` | `34deb31a` | `Array` | Array of 5 signed 32-bit ints |
| `mU32[].u32` | `4349b622` | `Array` | Array of 5 unsigned 32-bit ints |
| `mF32[].f32` | `c864d5bf` | `Array` | Array of 6 32-bit floats |
| `mV3f[].V3f` | `fb532a17` | `Array` | Array of 4 3-component vectors (each of which is an array of 3 32-bit floats) |
| `mU64[].u64` | `fc6ddc0c` | `Array` | Array of 3 unsigned 64-bit ints |

### Actor ID

Actor IDs are a number containing both a unique object ID and a port ID (which is only used by connections). 

The two can be separated by doing the following:
- For the object ID, take the number, divide it by 10, and floor the result
- For the port ID, take the number and modulo it by 10

As pseudocode:

```
objectId = floor(actorId / 10)
portIf = actorId % 10
```

### Actor Types

As far as I'm aware, these all of the possible actor types for Nodon that can actually be used:

| ActorType | Name |
|:----------|:------|
| `Invalid` | Placeholder slot for a Nodon |
| `FoundIrMarkerNode` | IR Motion Camera |
| `ButtonPressedNode` | Button |
| `IsTouchNode` | If Touched |
| `VibrateNode` | Vibrate |
| `GaugeNode` | Marker Display |
| `EmitIrLedNode` | IR Light |
| `AndNode` | AND |
| `NotNode` | NOT |
| `FlagNode` | Flag |
| `TimerNode` | Timer |
| `SpoitNode` | Target |
| `CommentNode` | Comment |
| `PlayBgmNode` | Background Music |
| `Move2dNode` | 2D Marker Display |
| `CalculationNode` | Calculator |
| `QuantizationNode` | Digitize |
| `AlwaysOnNode` | Continuous Marker Display |
| `AngleDistanceNode` | Angle Difference |
| `IntegerRandomNode` | Random |
| `OnStartNode` | On Start |
| `PlzObjBreakCountNode` | Object Break |
| `PlzRigidNode` | Object |
| `PlzCommentRigidNode` | Text |
| `PlzScoreRigidNode` | Number Object |
| `PlzMoveRigidNode` | Moving Object |
| `PlzRotateRigidNode` | Rotating Object |
| `PlzStretchRigidNode` | Extending Object |
| `PlzPullForceNode` | Attract Object |
| `PlzGeneratorNode` | Launch Object (10) |
| `PlzRopeNode` | Rope |
| `PlzTouchSensorNode` | Rope Connector |
| `PlzObjWarpEnterNode` | Teleport Object Entrance |
| `PlzObjWarpExitNode` | Teleport Object Exit |
| `PlzFancyRigidNode` | Fancy Object |
| `PlzHumanNode` | Person |
| `PlzCarNode` | Car |
| `PlzUfoNode` | UFO |
| `PlzHandNode` | Hand |
| `PlzHeadNode` | Head |
| `PlzCameraDirectionNode` | Camera Direction |
| `PlzCameraLookAtNode` | Camera Target |
| `PlzCameraViewAngleNode` | Camera Field of View |
| `PlzPlaySpeedNode` | Slow Time |
| `PlzGravityNode` | Reduce Gravity |
| `PlzFieldConfigNode` | World |
| `PlzResetNode` | Reset |
| `PlzExitNode` | End Game |
| `PlzChangeFileNode` | Swap Game |
| `WireWarpInNode` | Wormhole Entrance |
| `WireWarpOutNode` | Wormhole Exit |
| `ConstantNode` | Constant |
| `MappingNode` | Mapping |
| `PlzPositionSensorNode` | Location Sensor |
| `PlzAccelerationSensorNode` | Speed Sensor |
| `PlzAngleSensorNode` | Angle Sensor |
| `PlzRotationSensorNode` | Rotation Speed Sensor |
| `PlzBreakSensorNode` | Destroying Sensor |
| `PlzBrokenSensorNode` | Destroyed Sensor |
| `PlzGrabSensorNode` | Grabbed Sensor |
| `PlzJointSliderNode` | Free Slide Connector |
| `PlzCameraPositionNode` | Camera Position |
| `PlzBindCommanderNode` | Destroy Object |
| `ComparisonNode` | Comparison |
| `TriggerNode` | Trigger From 0 |
| `AtanNode` | Position -> Angle |
| `TrigonometricNode` | Angle -> Position |
| `SquareRootNode` | Square Root |
| `PlzJointSingleAxisSliderNode` | Slide Connector |
| `PlzGeneratorFewNode` | Launch Object (1) |
| `PlzGeneratorManyNode` | Launch Object (100) |
| `PlzTextureNode` | Texture |
| `AbsoluteValueNode` | Absolute Value |
| `NegationNode` | Inversion |
| `TouchPositionNode` | Touch Position |
| `PlzEasyCamera` | Game Screen |
| `TpbPuzzleClearNode` | Puzzle Clear |
| `TpbPuzzlePalletNode` | Unknown, but seems to be used somewhere |
| `IntegratedSurfaceUpwardNode` | If Face Up |
| `IntegratedAxisAngleNode` | Tilt |
| `PlzTpsCamera` | Camera |
| `TpbCounterNode` | Counter |
| `TpbPlaySoundNode` | Play Sound |
| `TpbPlayBgmNode` | Background Music |
| `PlzIntegratedEffectNode` | Effect |
| `IntegratedSwingedNode` | Shake |

There's also a number of unused Actor types, however these are likely just holdovers from Labo Toycon Garage, which GBG is built upon. The full list is here: https://github.com/jaames/game-builder-garage-editor/blob/main/src/objects/Nodon/ActorTypes.ts
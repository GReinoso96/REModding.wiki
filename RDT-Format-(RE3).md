```
byte                    unk0;
byte                    cameraCount;
byte                    tmdCount;
byte                    unk3;
byte                    unk4;
byte                    unk5;
byte                    unk6;
byte                    unk7;
uint32[22]              sectionOffsets;
...
CameraData[cameraCount]     cameraData;
TMDPointers[tmdCount]       tmdPointers;    // Section 11
CameraTrigger[cameraCount?] cameraTriggers; //Section 9
```

## Camera Data

```
int16   terminate;   // 0x01 means it's the last one
int16   cameraType;  // Unknown
Vector3 positionXYZ; // int32
Vector3 targetXYZ;
uint32  imageOffset; // In another file
```

## TMD Pointers

```
uint32 timOffset; // Image
uint32 tmdOffset; // Model
```

## Camera Triggers

```
int16   unk0;
int16   camId;
Vector2[4] zoneBoundary; // int16, one for each point in a square
```
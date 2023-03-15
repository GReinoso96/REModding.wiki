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
CameraData[cameraCount] cameraData;
TMDPointers[tmdCount]   tmdPointers;    //Section11
```

## Camera Data

```
int16   terminate;   //0x01 means it's the last one
int16   cameraType;  //Unknown
Vector3 positionXYZ;
Vector3 targetXYZ;
uint32  imageOffset; //In another file
```

## TMD Pointers

```
uint32 timOffset; //Image
uint32 tmdOffset; //Model
```
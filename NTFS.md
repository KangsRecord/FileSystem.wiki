[Home](https://github.com/KangsRecord/FileSystem/wiki/FileSystem-%EC%A0%95%EB%B3%B4)
***
# Attributes
|Attribute Value|Attribute Name|Description|
|:-----:|----|----|
|0x10|$STANDARD_INFORMATION|플래그, 접근, 수정, 생성시간, 소유자와 보안 ID 등의 정보|
|0x20|$ATTRIBUTE_LIST|다른 속성 정보들이 어디에 있는지 저장한 목록|
|0x30|$FILE_NAME|파일 이름(유니코드), 접근, 수정, 생성시간 저장|
|0x40|$VOLUME_VERSION|볼륨 정보 저장 (윈도우 NT에만 존재)|
|0x50|$OBJECT_ID|파일이나 디렉터리의 16바이트 고유한 식별자(윈도우 2000 이상 존재)|
|0x60|$VOLUME_NAME|볼륨 이름
|0x70|$VOLUME_INFORMATION|파일시스템 버전과 다른 플래그들|
|0x80|$DATA|파일 내용|
|0x90|$INDEX_ROOT|인덱스 트리의 루트노드|
|0xA0|$INDEX_ALLOCATION|$INDEX_ROOT 속성에 연결되어 있는 인덱스 노드들|
|0xB0|$BITMAP|$MFT 파일과 인덱스의 비트맵|
|0xC0|$SYMBOLIC_LINK|소프트 링크 정보(윈도우 NT에만 존재)|
|0xD0|$EA_INFORMATION|OS/2 응용프로그램과의 호환성을 위해 사용(HPFS)|
|0xE0|$EA|OS/2 응용프로그램과의 호환성을 위해 사용(HPFS)|
|0x100|$LOGGED_UTILITY_STREAM|암호화된 속성에 대한 키와 정보 저장(윈도우 2000 이상 존재)|
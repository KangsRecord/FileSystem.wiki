[Home](https://github.com/KangsRecord/FileSystem/wiki/FileSystem-%EC%A0%95%EB%B3%B4)
***
# MFT
|Entry Number|Entry Name|Description|
|:-----:|:-----:|-----|
|0|$MFT|NTFS에서의 모든 파일들의 MFT Entry 정보를 담고 있다.|
|1|$MFTMirr|$MFT 파일의 일부 백업 데이터를 담고 있다.|
|2|$LogFile|Meta Data의 트랜잭션 저널 정보를 담고 있다.|
|3|$Volume|볼륨의 레이블, 식별자, 버전 등의 여러 정보를 담고 있다.|
|4|$AttrDef|속성의 식별자, 이름, 크기 등의 정보를 담고 있다.|
|5|.|볼륨의 루트 디렉터리 정보를 담고 있다.|
|6|$Bitmap|볼륨의 클러스터 할당 정보를 담고 있다.|
|7|$Boot|볼륨이 부팅 가능할 경우 부트 섹터 정보를 담고 있다.|
|8|$BadClus|배드 섹터를 가지는 클러스터의 정보를 담고 있다.|
|9|$Secure|파일의 보안, 접근 제어와 관련된 정보를 담고 있다.|
|10|$Upcase|모든 유니코드 문자의 대문자|
|11|$Extend|$ObjID, $Quota, $Reparse points, $UsnJrnl 등의 추가적인 파일의 정보를 기록하기 위해서 사용하는 엔트리|
|12~15||미래를 위해서 예약된 영역으로 남겨둠|
|16~||포맷 후 생성되는 파일의 정보를 위해서 사용|
|-|$ObjID|파일 고유의 ID정보를 담고 있다.|
|-|$Quota|사용량의 정보를 담고 있다.|
|-|$Reparse|Reparse Point에 대한 정보를 담고 있다.|
|-|$UsnJrnl|파일, 디렉터리의 변경 정보를 담고 있다|    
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
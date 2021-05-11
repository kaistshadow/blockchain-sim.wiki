대규모 가상 노드 시뮬레이션에서 스토리지 사용량을 개선하기 위하여 BLEEP에서 제공하는 스토리지 공유 방법에 대하여 설명한다.
# Shadow 스토리지 공유 옵션 설정
Shadow 사용시, `storage_mode` 옵션(-o)으로 스토리지 공유 옵션에 대하여 설정 가능하다.
* disable: 스토리지 공유 비활성화
  * Shadow 구동시 공유 옵션이 없는 경우 자동적으로 설정됨
* segment: 데이터 공유 단위마다 1개의 파일을 만들며, <type_id>-<fileno>.txt의 형식으로 파일이 만들어짐
* fixed: 데이터 공유 segment들이 한 파일 안에 저장되며, 각 파일 크기가 10000byte를 초과하게 되는경우 새로운 파일을 생성하여 저장함
  * 파일 크기 제한에 대한 옵션은 추후 추가될 예정

사용 예시
```
shadow -d datadir -h 10000 -w 8 -o segment test.xml
```
# 스토리지 공유 시스템의 대상 파일 그룹에 대한 공유 설정
파일 데이터를 공유하기 위하여 개발자는 shadow/src/main/bleep_addon/storage_share/src/core/datatypes 디렉토리의 datatype.h, datatype.cpp를 수정해야한다.

datatype.h에서 각 공유 단위당 추가해야 할 내용은 다음과 같다.
* datatype macro 등록
`#define DATATYPE_<name> <number>`의 형식으로 기존 DATATYPE들과 겹치지 않는 숫자로 매크로 등록
* 필요한 멤버 함수를 포함하는 datatype class 선언
  * 임의의 datatype X에 대하여 `~X() override = default`, `int get_typeid() const override`, `int get_pivot(unsigned char*, size_t*, unsigned char**, size_t*) override`, `std::size_t hash_function(void*, size_t) override` 선언
  * `get_typeid()`의 경우 위에서 등록한 datatype macro를 반환

예시
```
#define DATATYPE_BITCOIN_REV  3
class bitcoin_rev : public datatype {
public:
    ~bitcoin_rev() override = default;
    int get_typeid() const override {return DATATYPE_BITCOIN_REV;}
    int get_pivot(unsigned char* left, size_t* leftsize, unsigned char** right, size_t* rightsize) override;
    std::size_t hash_function(void* ptr, size_t size) override;
};
```
datatype.cpp에서 각 공유 단위당 추가해야 할 내용은 다음과 같다.
* 헤더에서 선언한 데이터 타입을 이용한 변수 생성 및 datatype* get_matched_datatype(const char*) 함수 수정
   * Plugin에서 사용하는 파일이 어떤 데이터를 저장하는 파일인지 판정하기 위한 regular expression 패턴 매치
   * 패턴 매치 결과에 따라 생성한 변수의 포인터 리턴

예시
```
// regex matched
simple_data* d0 = new simple_data();
bitcoin_block* d1 = new bitcoin_block();
bitcoin_rev* d2 = new bitcoin_rev();
// 필요한 경우 datatype의 포인터를 추가로 생성

// 현재 linear한 패턴 매치로 인하여 datatype 개수에 비례하여 시간이 소요되며, 추후 개선 필요
datatype* get_matched_datatype(const char* filename) {
    std::regex r0(".*blk[0-9]{5}\.dat");
    std::regex r1(".*rev[0-9]{5}\.dat");
    // 필요한 경우 regular expression 추가 선언

    if (std::regex_match(filename, r0)) {
        return d1;
    }
    if (std::regex_match(filename, r1)) {
        return d2;
    }
    // 선언된 만큼 패턴 매치 수행

    return nullptr;
}
```
* 임의의 대상 datatype X의 멤버함수 구현
   * int X::get_pivot(unsigned char* left, size_t* leftsize, unsigned char** right, size_t* rightsize): 임의의 문자열 left와 해당 문자열의 크기를 참조하는 leftsize 파라미터를 받아 공유 가능한 데이터 조각에 대하여 왼쪽에서 오른쪽으로 패턴매치 수행. 만약 공유 가능한 어떠한 데이터 패턴도 아닌 경우 0을 반환. 공유 가능한 데이터 패턴이 발견된 경우 leftsize가 참조하는 크기 값을 해당 패턴의 크기로 변경하며, right가 참조하는 포인터는 해당 패턴의 이후 문자열의 시작점을 참조하도록 조정하고 rightsize가 참조하는 포인터는 남은 문자열의 크기 값을 참조하도록 변경.
   * std::size_t X::hash_function(void* ptr, size_t size): ptr 위치로부터 size만큼의 크기를 가지는 데이터에 대하여 해시값 생성.

예시
```
int bitcoin_rev::get_pivot(unsigned char* left, size_t* leftsize, unsigned char** right, size_t* rightsize) {
    if (*leftsize <= 8) {
        return 0;
    }
    size_t idx = 0;
    // magic byte (4 byte)
    unsigned char magic0[4] = {0xf9, 0xbe, 0xb4, 0xd9};
    unsigned char magic1[4] = {0x0b, 0x11, 0x09, 0x07};
    unsigned char magic2[4] = {0xfa, 0xbf, 0xb5, 0xda};
    if (!(memcmp(magic0, &left[idx], 4) || memcmp(magic1, &left[idx], 4) || memcmp(magic2, &left[idx], 4))) {
        // error case
        return 0;
    }
    idx += 4;
    // size (4 byte)
    size_t block_length = 0;
    for (int i = 3; i >= 0; i--) {
        block_length = block_length * 256 + (left[idx + i]);
    }
    if (block_length + 40> *leftsize) {
        return 0;
    }
    *right = &left[block_length + 40];
    *rightsize = *leftsize - (block_length + 40);
    *leftsize = block_length + 40;
    return 1;
}
std::size_t bitcoin_rev::hash_function(void* ptr, size_t size) {
    return 0;
}
```

# libft

C 표준 라이브러리 함수 일부와 문자열·출력·연결 리스트 보조 함수 43개를 직접 구현해 정적 라이브러리 `libft.a`로 묶은 42서울 과제다.

42의 이후 과제는 쓸 수 있는 함수가 제한되어 있어, 여기서 만든 함수들이 그 과제들의 기반이 된다. 자체 프레임워크를 유지보수한 경험이 있어, 한 번 제출하고 끝나는 구현이 아니라 계속 개선할 수 있는 구조를 목표로 했다. 제출한 뒤에도 이후 과제에서 쓰다가 발견한 문제를 이 저장소에서 고쳐 나갔다.

| 항목 | 내용 |
|---|---|
| 유형 | 42 과제 |
| 기간 | 2022.07 |
| 인원 | 개인 |
| 언어 | C, Make |

## 과제 개요

세 부분으로 나뉜 함수들을 구현해 `libft.a` 하나로 묶는다.

- Part 1: `libc` 함수 23개를 같은 동작으로 다시 구현한다 (`ft_strlen`, `ft_memmove`, `ft_atoi`, `ft_calloc` 등).
- Part 2: `libc`에 없는 문자열·출력 함수 11개를 구현한다 (`ft_split`, `ft_strjoin`, `ft_itoa`, `ft_putnbr_fd` 등).
- 보너스: 단일 연결 리스트 `t_list`를 다루는 함수 9개를 구현한다.

외부 함수는 `malloc`, `free`, `write`만 쓴다. 보너스까지 구현했다. 평가는 세 차례 받았고 결과는 차례로 19%, 125%, 125%다. 그 경위는 [개발 과정](#개발-과정)에 적었다.

## 주요 기능

- 문자 분류와 변환: `ft_isalpha`, `ft_isdigit`, `ft_isalnum`, `ft_isascii`, `ft_isprint`, `ft_toupper`, `ft_tolower`. `ft_isalpha`와 `ft_isalnum`은 참일 때 소문자 1, 대문자 2, 숫자 3을 돌려준다.
- 메모리: `ft_memset`, `ft_bzero`, `ft_memcpy`, `ft_memmove`, `ft_memchr`, `ft_memcmp`, `ft_calloc`.
- 문자열: `ft_strlen`, `ft_strlcpy`, `ft_strlcat`, `ft_strchr`, `ft_strrchr`, `ft_strncmp`, `ft_strnstr`, `ft_strdup`, `ft_substr`, `ft_strjoin`, `ft_strtrim`, `ft_split`, `ft_strmapi`, `ft_striteri`.
- 변환: `ft_atoi`, `ft_itoa`. `ft_atoi`는 `int` 범위를 벗어나면 `errno`를 `ERANGE`로, 숫자가 없으면 `EINVAL`로 설정한다.
- 출력: `ft_putchar_fd`, `ft_putstr_fd`, `ft_putendl_fd`, `ft_putnbr_fd`. `ft_putstr_fd`는 문자열을 1024바이트 단위로 묶어 `write`한다.
- 연결 리스트: `ft_lstnew`, `ft_lstadd_front`, `ft_lstadd_back`, `ft_lstsize`, `ft_lstlast`, `ft_lstdelone`, `ft_lstclear`, `ft_lstiter`, `ft_lstmap`. `ft_lstadd_front`는 `new`가 여러 노드로 이어진 리스트여도 뒤 노드를 잃지 않는다.

## 기술 스택

- C (`cc`, `-Wall -Wextra -Werror -O3`)
- GNU Make (`-MMD -MP`와 `-include`로 헤더 의존성을 추적한다)
- `ar`
- 검증: `norminette`, 그리고 `test.sh`가 차례로 실행하는 테스터 [Libftest](https://github.com/jtoty/Libftest), [libft-war-machine](https://github.com/ska42/libft-war-machine), [libft-unit-test](https://github.com/alelievr/libft-unit-test), [libftTester](https://github.com/Tripouille/libftTester), [francinette](https://github.com/xicodomingues/francinette)

## 빌드 및 실행

```bash
make          # Part 1, Part 2 함수로 libft.a를 만든다
make bonus    # 연결 리스트 함수까지 포함해 libft.a를 만든다
make clean    # 오브젝트 파일과 의존성 파일을 지운다
make fclean   # libft.a까지 지운다
make re       # 전부 지우고 다시 만든다
```

C 컴파일러(`cc`), GNU Make, `ar`이 필요하다.

만든 라이브러리는 `libft.h`를 포함하고 `-lft`로 링크해 쓴다.

```c
#include "libft.h"

int	main(void)
{
	char	**words;
	size_t	i;

	words = ft_split("hello libft world", ' ');
	i = 0;
	while (words && words[i])
	{
		ft_putendl_fd(words[i], 1);
		free(words[i++]);
	}
	free(words);
	return (0);
}
```

```bash
cc main.c -I. -L. -lft -o example
./example
```

```text
hello
libft
world
```

## 아키텍처

```text
libft.h       공개 선언 전체와 t_list 정의
ft_*.c        함수 하나에 파일 하나
Makefile      src_m(Part 1, Part 2)과 src_b(보너스)로 소스 목록을 나눈다
test.sh       norminette와 외부 테스터를 차례로 실행한다
```

- 함수마다 파일을 나누고 선언은 `libft.h` 하나에 모았다. 헤더 안에서는 `libc`의 원래 헤더(`ctype`, `strings`, `string`, `stdlib`)별, Part 2, 보너스 순으로 구분했다.
- Makefile은 목표가 `bonus`일 때만 `src_b`를 소스 목록에 넣는다. 그래서 `make`는 연결 리스트 함수를 포함하지 않는다.
- 라이브러리 안의 함수끼리 재사용한다. `ft_strjoin`은 `ft_strlen`, `ft_calloc`, `ft_strlcpy`를, `ft_split`은 `ft_calloc`과 `ft_substr`을, `ft_lstadd_front`는 `ft_lstlast`를 쓴다.

## 개발 과정

### 2024.04 유지보수
- Makefile의 `.DEFAULT_ON_ERROR` 오타를 `.DELETE_ON_ERROR`로 고치고, `-MMD -MP`를 `CFLAGS`에서 `CPPFLAGS`로 옮겼다.
- `ft_atoi`가 숫자가 없는 입력에 `errno`를 `EINVAL`로 설정하게 했다.
- `ft_put*_fd`가 `write`의 반환값을 받도록 고쳐 unused-result 경고를 없앴다.

### 2022.12 다른 과제에서 쓰며 개선
- 컴파일 옵션에 `-O3`를 추가했다.
- `ft_atoi`가 `errno`를 설정하게 하고 언더플로 때의 반환값을 고쳤다.
- `ft_isalpha`, `ft_isalnum`의 반환값을 문자 종류별로 나눴다.
- `ft_lstmap`, `ft_lstclear`, `ft_lstdelone`을 리팩터링했다.
- `ft_lstadd_front`의 메모리 누수를 고쳤다.

다른 과제에서 libft를 쓰다가 `ft_lstadd_front`의 문제를 발견했다. `new`로 넘긴 것이 단일 노드가 아니면 그 뒤에 이어진 노드들이 유실되어 메모리 누수가 생겼다. 기존 리스트를 `new`의 마지막 노드 뒤에 잇도록 고쳤다.

교육생들이 많이 쓰는 비공식 테스터 francinette도 이 문제를 검출할 수 있도록 테스트를 고쳐 [PR](https://github.com/xicodomingues/francinette/pull/43)을 냈다. 함수 요구사항을 해석하는 관점이 달랐고, 공식 채점기의 결과를 확인할 수 없는 상태에서 평가 기준에 영향을 줄 수 있다는 우려가 있어 PR은 반영되지 않았다. 그래서 고친 구현이 공식 채점기 Moulinette를 통과하는지 직접 확인하기로 했다. 이미 통과한 과제를 다시 제출해 세 번째 평가를 받았고 125%로 통과했다.

같은 기능을 과제마다 다시 구현하면 유지보수 비용이 늘어난다고 판단해, 기존 구현의 문제를 직접 고쳐 재사용하는 쪽을 택했다. `ft_lstadd_front`의 문제도 그렇게 계속 쓰는 과정에서 찾았다.

2023년에는 이 경험을 바탕으로 42서울의 수요지식회에서 "내 libft가 터지는 이유"라는 주제로 발표했다. 놓치기 쉬운 메모리 누수와 세그먼트 폴트를 다뤘고, 함수의 요구사항을 동작이 아닌 사용법의 관점에서 분석하는 방법을 소개했다. 마지막에는 신뢰할 수 있는 라이브러리를 어떻게 만들지 약 30명의 참여자와 토론했다. 이 발표는 2023년에 열린 수요지식회 50개 가운데 교육생 피드백이 가장 좋았던 주제로 뽑혀, 12월 수요박람회의 연사 4명 중 한 명으로 선정되었다.

### 2022.09 제출 뒤 첫 정리
- Makefile을 리팩터링했다. 소스 목록을 `src_m`과 `src_b`로 나누고 `-MMD -MP`로 헤더 의존성을 추적하게 했다.
- `ft_put*_fd`에서 `fd < 0` 검사를 제거했다.
- `ft_atoi`의 오버플로 결과를 `atoi`와 같게 고쳤다.

과제를 통과한 뒤에는 이후 모든 과제에서 이 라이브러리를 의도에 맞게 최대한 활용할 방법을 고민했다. 그 과정에서 필요해진 수정을 이 저장소에 반영했다.

### 2022.07 과제 구현과 제출
- Part 1의 `libc` 함수를 구현했다.
- Part 2의 문자열·출력 함수와 보너스 연결 리스트 함수를 구현했다.
- norminette와 외부 테스터를 차례로 실행하는 `test.sh`를 추가했다.
- norm 오류와 테스터가 찾은 오류를 고쳤다.
- `ft_calloc`의 오버플로 검사를 제거했다.

첫 평가 직전, 모의평가에서 `ft_calloc`이 오버플로를 미리 막아야 한다는 피드백을 받아 검증 로직을 추가했다. 추가한 로직이 문제가 되어 Moulinette를 통과하지 못했고, 첫 평가는 19%로 끝났다. [검증 로직을 제거](https://github.com/iijung/libft/commit/a9451aec562422c2b02b0440aa3f82c685587b1f)한 뒤 두 번째 평가에서 125%로 통과했다.

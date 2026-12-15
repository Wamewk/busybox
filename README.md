* 기본 구조

./busybox install --atomic [option 1] [option2] ... FileA FileB



* --atomic 사용 방법 :

> cd ~/busybox 															<< Github에서 프로젝트를 fork한 위치로 이동

> make defconfig

> sed -i 's/CONFIG_TC=y/# CONFIG_TC is not set/' .config

> yes "" | make oldconfig

> make -j$(nproc)

> ./busybox install --help



* 세부 옵션

-v : 상세 출력, FileA -> FileB 로그를 화면에 띄워준다.

-m 0644 : 권한 지정, 생략 시 install의 기본 값인 0755의 권한으로 설치된다. fchmod를 검증하고자 할 때 사용.

-p : 타임스탬프, 원본 파일(FileA)의 수정 시간이 그대로 유지되는지 테스트

-s : 심볼릭 스트림, 컴파일된 실행 파일을 대상으로, 심볼 제거 후 재오픈 로직을 테스트할 때 사용

-D : 상위 디렉토리 생성, 존재하지 않는 경로에 한 번에 설치할 때 추가

-t DIR : 여러 파일을 한 폴더로 한꺼번에 설치할 때 사용.



* 예제 코드



1. 도움말 출력

> ./busybox install --help



==========================



2. 원자적 교체 확인



# 테스트용 디렉토리 및 파일 생성

>mkdir -p /tmp/test_install

> echo "old_data" > /tmp/test_install/target.txt

> echo "new_data" > /tmp/test_install/source.txt



# 기존 target.txt의 inode 번호 확인 (맨 앞 숫자가 inode 번호)

> ls -li /tmp/test_install/target.txt



# --atomic 옵션으로 설치 실행 (권한 0644, 상세 출력 -v 포함)

> ./busybox install --atomic -v -m 0644 /tmp/test_install/source.txt /tmp/test_install/target.txt



# 교체 후 inode 번호가 새로 바뀌었는지 & 내용이 갱신되었는지 확인

> ls -li /tmp/test_install/target.txt

> cat /tmp/test_install/target.txt



==> target.txt의 inode 번호가 이전과 다른 번호로 바뀌어야 하며, 임시 파일의 찌꺼기가 남아 있지 않아야 한다. 또한 권한이 -rw-r--r--(0644)로 적용되어 있어야 한다.



==========================



3. 예외 차단 확인



# 자기 자신 덮어쓰기 차단 확인 (에러 메시지 출력 후 실패해야 정상)

> ./busybox install --atomic /tmp/test_install/target.txt /tmp/test_install/target.txt



# 심볼릭 링크 덮어쓰기 차단 확인

> ln -s /tmp/test_install/target.txt /tmp/test_install/sym.txt

./busybox install --atomic /tmp/test_install/source.txt /tmp/test_install/sym.txt



# 하드 링크 파일 덮어쓰기 차단 확인

> ln /tmp/test_install/target.txt /tmp/test_install/hard.txt

./busybox install --atomic /tmp/test_install/source.txt /tmp/test_install/hard.txt



# 테스트 폴더 정리

> rm -rf /tmp/test_install


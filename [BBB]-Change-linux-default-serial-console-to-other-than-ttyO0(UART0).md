linux default serial console이 ttyO0(UART0)로 되어 있다. 이를 다른 UART로 변경하는 방법을 설명합니다.
이 설명에서는 ttyO1(UART1)으로 변경한다.

### 0. uEnv.txt의 UART1을 enable한다.

```
```

### 1. U-boot의 command mode로 진입한다.

```
U-Boot SPL 2017.03-00002-gd12b1519b4 (Mar 14 2017 - 10:28:26)
...
Press SPACE to abort autoboot in 2 seconds
=> 
```

### 2. U-boot의 environment variable 중 init_console의 값을 아래와 같이 변경한다.

```
=> printenv init_console
init_console=if test $board_name = A335_ICE; then setenv console ttyO3,115200n8;else setenv console ttyO0,115200n8;fi;
=> setenv init_console 'if test $board_name = A335_ICE; then setenv console ttyO3,115200n8;else setenv console ttyO1,115200n8;fi;'
=> printenv init_console
init_console=if test $board_name = A335_ICE; then setenv console ttyO3,115200n8;else setenv console ttyO1,115200n8;fi;
```

### 3. bootcmd를 실행한다.

```
=> run bootcmd
board_name=[A335BNLT] ...
board_rev=[00C0] ...
...
debug: [console=ttyO1,115200n8 bone_capemgr.enable_partno=BB-UART1,BB-UART2 root=UUID=edc0f2a5-864d-4332-96ef-0de8f246cfd2 ro rootfstype=ext4 rootwait coherent_pool=1M net.ifnames=0 cape_universal=enable] ...
...
Starting kernel ...
```

### Note

init_console의 변경사항을 저장하기가 되지 않는다. 확인 필요하다.

U-boot의 default serial console용 UART 변경 방법은 따로 확인 필요하다.

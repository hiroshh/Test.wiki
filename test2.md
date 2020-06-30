# 評価網羅率の測定方法

### 1. 網羅率を測定するソースのコンパイルオプションに-coverageオプションを追加する
```
 GCCFLAGS = --std=c11 -pthread -D_SVID_SOURCE $(DEBUG) $(OPT) -coverage
```
ビルドすると
.oと同じディレクトリに.gcnoというファイルが作成されます。
ここにソースも置いておく。

```
$ ls -lrt memory.*
-rw-rw-r--. 1 hoge hoge  4902 Jun 30 08:34 memory.c
-rw-rw-r--. 1 hoge hoge  5460 Jun 30 08:39 memory.gcno　<--- このファイルが作成される
-rw-rw-r--. 1 hoge hoge 19704 Jun 30 08:39 memory.o
```
### 2. テストプログラムを実行する
テストプログラムを実行すると網羅率測定対象のソースの実行情報が格納された
*.gcda
というファイルが作成されます。
```
$ ls -lrt memory.*
-rw-rw-r--. 1 hoge hoge  4902 Jun 30 08:34 memory.c
-rw-rw-r--. 1 hoge hoge  5460 Jun 30 08:39 memory.gcno
-rw-rw-r--. 1 hoge hoge 19704 Jun 30 08:39 memory.o
-rw-rw-r--. 1 hoge hoge  1356 Jun 30 09:14 memory.gcda <--- このファイルが作成される
```
### 3. カバレッジを算出する
```
$ gcov xxxxxx.gcda
```
を実行するとカバレッジを計算してくれて、実行されたコードの情報が記載された
*.c.gcov
というファイルが作成されます。

```
$ gcov memory.gcda
File 'memory.c'
Lines executed:90.24% of 82 <--- 網羅率
Creating 'memory.c.gcov'

File 'urpc_time.h'
Lines executed:100.00% of 5
Creating 'urpc_time.h.gcov'

$ ls -lrt memory.*
-rw-rw-r--. 1 hoge hoge  4902 Jun 30 08:34 memory.c
-rw-rw-r--. 1 hoge hoge  5460 Jun 30 08:39 memory.gcno
-rw-rw-r--. 1 hoge hoge 19704 Jun 30 08:39 memory.o
-rw-rw-r--. 1 hoge hoge  1356 Jun 30 09:14 memory.gcda
-rw-rw-r--. 1 hoge hoge  8197 Jun 30 09:15 memory.c.gcov　<--- このファイルが作成される
```
*.c.gcovというファイルを参照すると実行された回数と実行されてないコードが確認できます。
```
$ vi memory.c.gcov
-------------------------------------------------------------------------
    :
    :
119242239:  165:       while (uc->active->end - uc->active->begin < asize) {
119242194:  166:               uint32_t new_free = _gc_buffer(uc, asize);
119242194:  167:               if (new_free < asize) {
        -:  168:                        // TODO: delay, count, timeout
119242174:  169:                       if (timediff_us(ts) > URPC_ALLOC_TIMEOUT_US) {
        1:  170:                                eprintf("ERROR: alloc_payload timed out!\n");
        1:  171:                                return 0;
        -:  172:                        }
        -:  173:                } else {
      205:  174:                        break;
        -:  175:                }
        -:  176:        }
      328:  177:        if (uc->active->begin + asize > uc->active->end) {
    #####:  178:                printf("alloc: begin=%u end=%u asize=%u\n",
    #####:  179:                       uc->active->begin, uc->active->end, asize);
    #####:  180:                return 0;
        -:  181:        }
        -:  182:
      328:  183:        res.c.offs = uc->active->begin;
      328:  184:        uc->active->begin += ALIGN8B(size);
      328:  185:        res.c.len = size;
    :
    :
--------------------------------------------------------------------------
```
※「#####」の行が実行されていないコード

※ 追加でテストを実行すればどんどん実行された実績が追加されていきます。

※「#####」の行が実行されるようなテストを実施して網羅率を上げていく。

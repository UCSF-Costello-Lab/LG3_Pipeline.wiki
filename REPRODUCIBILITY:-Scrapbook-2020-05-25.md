Define shell function:
```sh
prune_gatk() { sed -E '/^(real|user|sys)/d' | sed -E 's/[0-9][0-9]:..:..,[0-9][0-9][0-9]/hh:mm:ss,uuu/g' | sed -E 's/[A-Z][a-z]+, [0-9]+ [A-Z][a-z]+ 20[0-9][0-9] ..:..:../ddd, DD MMM YYYY hh:mm:ss/g' | sed -E 's/[0-9a-zA-Z+]{8,}/<hash-code>/g' | sed -E 's/Content-Length: [0-9]+/Content-Length: <length>/g'; }

prune() { echo "$1" | sed -E 's/lg3-demo-[^/]+/lg3-demo/g' | sed -E 's/LG3_Pipeline-[0-9-]+/LG3_Pipeline/g' | sed -E 's/[0-9]+.cclc01.som.ucsf.edu/NNN.cclc01.som.ucsf.edu/g' | sed -E 's/2020-..-.. ..:..:../YYYY-MM-DD hh:mm:ss/g' | prune_gatk; }
```

Compare:

```sh
[cbctest2@n17 lg3-demo-2019-03-23]$ s=../lg3-demo-2018-12-27
[cbctest2@n17 lg3-demo-2019-03-23]$ f=_Recal_Patient157t10.out
[cbctest2@n17 lg3-demo-2019-03-23]$ diff -w -u <(prune "$(cat "$s/$f")") <(prune "$(cat "$f")") | head
--- /dev/fd/63  2020-05-25 20:21:37.459016994 -0700
+++ /dev/fd/62  2020-05-25 20:21:37.460017022 -0700
@@ -48,7 +48,7 @@
 - ILIST=/home/<hash-code>/shared/LG3_<hash-code>_HIDE/<hash-code>/SeqCap_EZ_Exome_v3_capture.<hash-code>_list
 ------------------------------------------------------
 [Recal] Base quality <hash-code> (bigmem version)
-Mon May 18 11:09:21 PDT 2020
+Sun May 17 09:36:03 PDT 2020
 ------------------------------------------------------
 [Recal] <hash-code> Group: <hash-code>
...
```
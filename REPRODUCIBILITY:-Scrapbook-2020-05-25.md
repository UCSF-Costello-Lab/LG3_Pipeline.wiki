Define shell function:
```sh
prune_gatk() { sed -E '/^(real|user|sys)/d' | sed -E 's/[0-9][0-9]:..:..,[0-9][0-9][0-9]/hh:mm:ss,uuu/g' | sed -E 's/[A-Z][a-z]+, [0-9]+ [A-Z][a-z]+ 20[0-9][0-9] ..:..:../ddd, DD MMM YYYY hh:mm:ss/g' | sed -E 's/[0-9a-zA-Z+]{8,}/<hash-code>/g' | sed -E 's/Content-Length: [0-9]+/Content-Length: <length>/g'; }

prune() { sed -E 's/lg3-demo-[^/]+/lg3-demo/g' | sed -E 's/LG3_Pipeline-[0-9-]+/LG3_Pipeline/g' | sed -E 's/[0-9]+.cclc01.som.ucsf.edu/NNN.cclc01.som.ucsf.edu/g' | sed -E 's/2020-..-.. ..:..:../YYYY-MM-DD hh:mm:ss/g' | prune_gatk; }
```

Compare:

```sh
[cbctest2@n17 lg3-demo-2019-03-23]$ s=../lg3-demo-2018-12-27
[cbctest2@n17 lg3-demo-2019-03-23]$ f=_Recal_Patient157t10.out
[cbctest2@n17 lg3-demo-2019-03-23]$  diff -w -u <(cat "$s/$f" | prune) <(cat "$f" | prune) | bat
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

also
```diff
$ cat "$s/$f" | prune > a; cat "$f" | prune > b; git diff -U0 --word-diff --no-index a b
[cbctest2@n17 lg3-demo-2019-03-23]$ cat "$s/$f" | prune > a; cat "$f" | prune > b; git diff -U0 --word-diff --no-index a b | head -20
diff --git a/a b/b
index d2b2376..397fcd2 100644
--- a/a
+++ b/b
@@ -51 +51 @@ Input:
[-Mon-]{+Sun+} May [-18 11:09:21-]{+17 09:36:03+} PDT 2020
@@ -70 +70 @@ WARN  hh:mm:ss,uuu <hash-code> - Error <hash-code>: PUT '/GATK_Run_Reports/<hash
WARN  hh:mm:ss,uuu <hash-code> - Error <hash-code>: PUT '/GATK_Run_Reports/<hash-code>.report.xml.gz' -- <hash-code>: 403, <hash-code>: <hash-code>, Request Headers: [Content-Length: <length>, Content-MD5: [-<hash-code>==,-]{+/<hash-code>==,+} Content-Type: <hash-code>/octet-stream, x-amz-meta-md5-hash: <hash-code>, Date: ddd, DD MMM YYYY hh:mm:ss GMT, <hash-code>: AWS <hash-code>:<hash-code>=, User-Agent: JetS3t/0.8.1 (Linux/2.6.32-504.12.2.el6.<hash-code>.x86_64; amd64; en; JVM 1.6.0_27), Host: s3.<hash-code>.com, Expect: 100-<hash-code>], <hash-code> Headers: [x-amz-request-id: <hash-code>, x-amz-id-2: [-k/<hash-code>/<hash-code>=,-]{+<hash-code>/<hash-code>=,+} Content-Type: <hash-code>/xml, <hash-code>-<hash-code>: chunked, Date: ddd, DD MMM YYYY hh:mm:ss GMT, <hash-code>: close, Server: <hash-code>] 
@@ -83 +83 @@ WARN  hh:mm:ss,uuu <hash-code> - Error <hash-code>: PUT '/GATK_Run_Reports/<hash
WARN  hh:mm:ss,uuu <hash-code> - Error <hash-code>: PUT '/GATK_Run_Reports/<hash-code>.report.xml.gz' -- <hash-code>: 403, <hash-code>: <hash-code>, Request Headers: [Content-Length: <length>, Content-MD5: [-GB/<hash-code>==,-]{+<hash-code>==,+} Content-Type: <hash-code>/octet-stream, x-amz-meta-md5-hash: <hash-code>, Date: ddd, DD MMM YYYY hh:mm:ss GMT, <hash-code>: AWS [-<hash-code>:<hash-code>=,-]{+<hash-code>:<hash-code>/<hash-code>=,+} User-Agent: JetS3t/0.8.1 (Linux/2.6.32-504.12.2.el6.<hash-code>.x86_64; amd64; en; JVM 1.6.0_27), Host: s3.<hash-code>.com, Expect: 100-<hash-code>], <hash-code> Headers: [x-amz-request-id: <hash-code>, x-amz-id-2: [-/<hash-code>/<hash-code>=,-]{+<hash-code>/fNeic=,+} Content-Type: <hash-code>/xml, <hash-code>-<hash-code>: chunked, Date: ddd, DD MMM YYYY hh:mm:ss GMT, <hash-code>: close, Server: <hash-code>] 
@@ -87 +87 @@ WARN  hh:mm:ss,uuu <hash-code> - Error <hash-code>: PUT '/GATK_Run_Reports/<hash
WARN  hh:mm:ss,uuu <hash-code> - Error <hash-code>: PUT '/GATK_Run_Reports/<hash-code>.report.xml.gz' -- <hash-code>: 403, <hash-code>: <hash-code>, Request Headers: [Content-Length: <length>, Content-MD5: [-<hash-code>/zQ==,-]{+<hash-code>==,+} Content-Type: <hash-code>/octet-stream, x-amz-meta-md5-hash: <hash-code>, Date: ddd, DD MMM YYYY hh:mm:ss GMT, <hash-code>: AWS [-<hash-code>:dd8c9b/<hash-code>=,-]{+<hash-code>:<hash-code>=,+} User-Agent: JetS3t/0.8.1 (Linux/2.6.32-504.12.2.el6.<hash-code>.x86_64; amd64; en; JVM 1.6.0_27), Host: s3.<hash-code>.com, Expect: 100-<hash-code>], <hash-code> Headers: [x-amz-request-id: <hash-code>, x-amz-id-2: [-<hash-code>/<hash-code>=,-]{+<hash-code>=,+} Content-Type: <hash-code>/xml, <hash-code>-<hash-code>: chunked, Date: ddd, DD MMM YYYY hh:mm:ss GMT, <hash-code>: close, Server: <hash-code>] 
@@ -91 +91 @@ WARN  hh:mm:ss,uuu <hash-code> - Error <hash-code>: PUT '/GATK_Run_Reports/<hash
WARN  hh:mm:ss,uuu <hash-code> - Error <hash-code>: PUT '/GATK_Run_Reports/<hash-code>.report.xml.gz' -- <hash-code>: 403, <hash-code>: <hash-code>, Request Headers: [Content-Length: <length>, Content-MD5: <hash-code>==, Content-Type: <hash-code>/octet-stream, x-amz-meta-md5-hash: <hash-code>, Date: ddd, DD MMM YYYY hh:mm:ss GMT, <hash-code>: AWS [-<hash-code>:<hash-code>/<hash-code>=,-]{+<hash-code>:<hash-code>=,+} User-Agent: JetS3t/0.8.1 (Linux/2.6.32-504.12.2.el6.<hash-code>.x86_64; amd64; en; JVM 1.6.0_27), Host: s3.<hash-code>.com, Expect: 100-<hash-code>], <hash-code> Headers: [x-amz-request-id: <hash-code>, x-amz-id-2: [-<hash-code>/<hash-code>=,-]{+<hash-code>=,+} Content-Type: <hash-code>/xml, <hash-code>-<hash-code>: chunked, Date: ddd, DD MMM YYYY hh:mm:ss GMT, <hash-code>: close, Server: <hash-code>] 
@@ -115 +115 @@ WARN  hh:mm:ss,uuu <hash-code> - Error <hash-code>: PUT '/GATK_Run_Reports/<hash
[Recal] <hash-code>! [-Mon-]{+Sun+} May [-18 15:38:56-]{+17 12:57:51+} PDT 2020
@@ -193 +193 @@ Input:
WARN  hh:mm:ss,uuu <hash-code> - Error <hash-code>: PUT '/GATK_Run_Reports/<hash-code>.report.xml.gz' -- <hash-code>: 403, <hash-code>: <hash-code>, Request Headers: [Content-Length: <length>, Content-MD5: [-<hash-code>/u8SA/YQ==,-]{+<hash-code>==,+} Content-Type: <hash-code>/octet-stream, x-amz-meta-md5-hash: <hash-code>, Date: ddd, DD MMM YYYY hh:mm:ss GMT, <hash-code>: AWS [-<hash-code>:<hash-code>/<hash-code>=,-]{+<hash-code>:<hash-code>=,+} User-Agent: JetS3t/0.8.1 (Linux/2.6.32-504.12.2.el6.<hash-code>.x86_64; amd64; en; JVM 1.6.0_27), Host: s3.<hash-code>.com, Expect: 100-<hash-code>], <hash-code> Headers: [x-amz-request-id: <hash-code>, x-amz-id-2: [-<hash-code>/Ik=,-]{+<hash-code>=,+} Content-Type: <hash-code>/xml, <hash-code>-<hash-code>: chunked, Date: ddd, DD MMM YYYY hh:mm:ss GMT, <hash-code>: close, Server: <hash-code>] 
@@ -197 +197 @@ INFO  hh:mm:ss,uuu <hash-code> - <hash-code> <hash-code> type of <hash-code>.UG.
WARN  hh:mm:ss,uuu <hash-code> - Error <hash-code>: PUT '/GATK_Run_Reports/<hash-code>.report.xml.gz' -- <hash-code>: 403, <hash-code>: <hash-code>, Request Headers: [Content-Length: <length>, Content-MD5: <hash-code>==, Content-Type: <hash-code>/octet-stream, x-amz-meta-md5-hash: <hash-code>, Date: ddd, DD MMM YYYY hh:mm:ss GMT, <hash-code>: AWS [-<hash-code>:<hash-code>=,-]{+<hash-code>:<hash-code>/<hash-code>=,+} User-Agent: JetS3t/0.8.1 (Linux/2.6.32-504.12.2.el6.<hash-code>.x86_64; amd64; en; JVM 1.6.0_27), Host: s3.<hash-code>.com, Expect: 100-<hash-code>], <hash-code> Headers: [x-amz-request-id: <hash-code>, x-amz-id-2: [-i/<hash-code>=,-]{+<hash-code>=,+} Content-Type: <hash-code>/xml, <hash-code>-<hash-code>: chunked, Date: ddd, DD MMM YYYY hh:mm:ss GMT, <hash-code>: close, Server: <hash-code>] 
```

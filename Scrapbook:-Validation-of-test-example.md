# Validation of test example

The reference results to compare to:
```sh
truth=/cbc/henrik/LG3_Pipeline/tests/Patient157t-truth-20180914
```

## Existance of folders and files

The following output should be empty (because the exact same folders and files should exist):
```sh
$ diff -u <(tree -I '*_2018*' output) <(tree -I '*_2018*' ${truth}/output)
```

## _run_Trim

The following output should be empty (because all files should be of identical size):
```sh
$ diff -u <(cd ${truth}; du -b output/Z00*t-trim/*) <(du -b output/Z00*t-trim/*)
```	     

## _run_Align_gz

The following output should be empty (because all files should be of identical size):
```sh
$ diff -u <(cd ${truth}; du -b output/LG3/exomes/Z00*t/*) <(du -b output/LG3/exomes/Z00*t/*)
``` 

## _run_Recal

The following output should be empty (because all the BAI files should be of identical size):
```sh
diff -u <(cd ${truth}; du -b output/LG3/exomes_recal/Patient157t/*.bai) <(du -b output/LG3/exomes_recal/Patient157t/*.bai)
```

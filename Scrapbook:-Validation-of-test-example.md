# Validation of test example

The reference results to compare to:
```sh
truth=/cbc/henrik/LG3_Pipeline/tests/Patient157t-truth-20180914
```

## Existence of folders and files

The following output should be empty (because all files should exist):

```sh
diff -u <(tree -I '*_2018*' output) <(cd ${truth}; tree -I '*_2018*' output)
```

## _run_Trim

The following output should be empty (because all files should be of identical sizes):
```sh
path=output
diff -u <(tree ${path}/Z00*t-trim) <(cd ${truth}; tree ${path}/Z00*t-trim)
diff -u <(du -b ${path}/Z00*t-trim/*) <(cd ${truth}; du -b ${path}/Z00*t-trim/*)
```	     

## _run_Align_gz

The following output should be empty (because all files should be of identical sizes):
```sh
path=output/LG3/exomes
diff -u <(tree ${path}) <(cd ${truth}; tree ${path})
diff -u <(cd ${truth}; du -b ${path}/Z00*t/*) <(du -b ${path}/Z00*t/*)
``` 


## _run_Recal

The following output should be empty (because all files should be of the "human-readable" size and BAI files of identical size):
```sh
path=output/LG3/exomes_recal
diff -u <(tree ${path}) <(cd ${truth}; tree ${path})
diff -u <(cd ${truth}; du -h ${path}/Patient*t/*) <(du -h ${path}/Patient*t/*)
diff -u <(cd ${truth}; du -h ${path}/Patient*t/germline/*) <(du -h ${path}/Patient*t/germline/*)
diff -u <(cd ${truth}; du -b ${path}/Patient*t/*.bai) <(du -b ${path}/Patient*t/*.bai)
```
 
## _run_MutDet

The following output should be empty (because all files should be of the "human-readable" size):

```sh
path=output/LG3/mutations
diff -u <(tree -I '*.bed' ${path}) <(cd ${truth}; tree -I '*.bed' ${path})
diff -u <(cd ${truth}; du -h ${path}/Patient*t_mutect/* | grep -vF .bed) <(du -h ${path}/Patient*t_mutect/* | grep -vF .bed)
```

When `_run_PostMut_`, which produce BED files, has been, we can do a full comparison:
```sh
diff -u <(tree ${path}) <(cd ${truth}; tree ${path})
## FIXME: Is this one true?!?
diff -u <(cd ${truth}; du -h ${path}/Patient*t_mutect/*) <(du -h ${path}/Patient*t_mutect/*)
```

## _run_Pindel

The following output should be empty (because all files should be of the "human-readable" size):

```sh
path=output/LG3/pindel
diff -u <(tree ${path}) <(cd ${truth}; tree ${path})
diff -u <(cd ${truth}; wc -l ${path}/Patient*t.pindel.cfg) <(wc -l ${path}/Patient*t.pindel.cfg)
diff -u <(cd ${truth}; du -h ${path}/Patient*t_pindel/*) <(du -h ${path}/Patient*t_pindel/*)
```

## _run_PostMut

The following output should be empty (because all files should be of the "human-readable" size):

```sh
path=output/LG3/MAF
diff -u <(tree ${path}) <(cd ${truth}; tree ${path})
diff -u <(cd ${truth}; du -h ${path}/Patient*t_*/*) <(du -h ${path}/Patient*t_*/*)
```
and
```sh
path=output/LG3/MutInDel
diff -u <(tree ${path}) <(cd ${truth}; tree ${path})
## FIXME: Is this true?
diff -u <(cd ${truth}; du -h ${path}/*) <(du -h ${path}/*)
```
# Validation of test example

The reference results to compare to:
```sh
truth=/cbc/henrik/LG3_Pipeline/tests/Patient157t-truth-20180914
```

## Existance of folders and files

```sh
$ diff -u <(tree -I '*_2018*' output) <(cd ${truth}; tree -I '*_2018*' output)
```

## _run_Trim

The following output should be empty (because all files should be of identical sizes):
```sh
$ path=output
$ diff -u <(tree ${path}/Z00*t-trim) <(cd ${truth}; tree ${path}/Z00*t-trim)
$ diff -u <(du -b ${path}/Z00*t-trim/*) <(cd ${truth}; du -b ${path}/Z00*t-trim/*)
```	     

## _run_Align_gz

The following output should be empty (because all files should be of identical sizes):
```sh
$ path=output/LG3/exomes
$ diff -u <(tree ${path}) <(cd ${truth}; tree ${path})
$ diff -u <(cd ${truth}; du -b ${path}/Z00*t/*) <(du -b ${path}/Z00*t/*)
``` 


## _run_Recal

The following output should be empty (because all the BAI files should be of identical sizes):
```sh
$ path=output/LG3/exomes_recal
$ diff -u <(tree ${path}) <(cd ${truth}; tree ${path})
$ diff -u <(cd ${truth}; du -b ${path}/Patient*t/*.bai) <(du -b ${path}/Patient*t/*.bai)
$ diff -u <(cd ${truth}; du -b ${path}/Pati/Patient*t/germline/ent*t/*{alignment_summary,hybrid_selection,insert_size}_metrics) <(du -b ${path}/Patient*t/*{alignment_summary,hybrid_selection,insert_size}_metrics)
``` 

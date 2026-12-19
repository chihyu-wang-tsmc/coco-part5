# coco-part5（COCO，第 5／5 個）

這個 repo 放：9 個檔案（`train-00034-of-00040-edcd109018ecaf95.parquet` part02～part09～`dataset_infos.json`）。

COCO 整份 19.97 GB，分成 5 個 repo，每個約 4 GB，給有大小限制的鏡像工具下載。要用某個檔案，放它的 repo 都要下載，對照表在下面。

## 資料集

| 項目 | 說明 |
|---|---|
| 內容 | 一般照片的物體框 |
| 訓練步驟 | ⑤ SFT |
| 規模 | 122,218 張 |
| 用到的訓練框架 | ms-swift |
| 授權 | 頁面沒標示 |

授權是 2026-12-17 從資料集頁面查的；「頁面沒標示」代表頁面沒寫授權，使用前要先確認。原作者的說明和引用方式在 `coco/README.md`（Hugging Face 上的 dataset card，原樣保留）。

## 來源

[detection-datasets/coco](https://huggingface.co/datasets/detection-datasets/coco)，revision `cf0b22332314a937e9dc8a1957b21725430bb41d`，2026-12-18 下載，收錄 44 個檔案、19,966,847,733 bytes，內容沒有修改。每個檔案都核對了位元組數；Git LFS 檔案的 SHA-256 和 Hugging Face 公布的值相同，其他小檔案的 git blob SHA-1 和 Hugging Face 的值相同。`SHA256SUMS` 是下載時算的。

沒有收錄 Hugging Face 的 `.gitattributes`：它只是 Hugging Face 端的 Git LFS 設定，放進來反而會讓有裝 git-lfs 的電腦誤判檔案。

## 收錄範圍

| 檔案（`coco/` 底下） | 大小（bytes） | 放在 |
|---|---|---|
| `README.md` | 58 | part1 |
| `data/train-00000-of-00040-67e35002d152155c.parquet` | 484,730,488 | part1:00-09 |
| `data/train-00001-of-00040-2c2b33b9504aa843.parquet` | 489,141,072 | part1:00-09 |
| `data/train-00002-of-00040-58e30306870b1de7.parquet` | 474,105,096 | part1:00-09 |
| `data/train-00003-of-00040-a77e00648e423963.parquet` | 479,593,067 | part1:00-09 |
| `data/train-00004-of-00040-1df1755d6f7c9b17.parquet` | 480,276,130 | part1:00-09 |
| `data/train-00005-of-00040-29ccfc8f52cfc9cb.parquet` | 472,807,771 | part1:00-09 |
| `data/train-00006-of-00040-76f2d663d51dca0a.parquet` | 483,306,469 | part1:00-09 |
| `data/train-00007-of-00040-797508421c59b99d.parquet` | 477,341,592 | part1:00-09 |
| `data/train-00008-of-00040-7ad10a6d6b442ef9.parquet` | 480,597,166 | part1:00-04,part2:05-09 |
| `data/train-00009-of-00040-edc6018bb7abeee3.parquet` | 475,484,942 | part2:00-09 |
| `data/train-00010-of-00040-068d922af9742c1a.parquet` | 480,004,179 | part2:00-09 |
| `data/train-00011-of-00040-2cf010e9592da434.parquet` | 482,981,431 | part2:00-09 |
| `data/train-00012-of-00040-e26d7a054b1f8c7f.parquet` | 477,138,169 | part2:00-09 |
| `data/train-00013-of-00040-00a967ab3e2568fd.parquet` | 475,551,952 | part2:00-09 |
| `data/train-00014-of-00040-4f6a348405f3725f.parquet` | 477,175,634 | part2:00-09 |
| `data/train-00015-of-00040-ae8972f628750cea.parquet` | 478,932,922 | part2:00-09 |
| `data/train-00016-of-00040-377112973594380c.parquet` | 477,857,491 | part2:00-09 |
| `data/train-00017-of-00040-e2f542f29ca61356.parquet` | 476,797,968 | part2:00,part3:01-09 |
| `data/train-00018-of-00040-3650ae2c12a832eb.parquet` | 474,175,070 | part3:00-09 |
| `data/train-00019-of-00040-f262669c6302eb2d.parquet` | 475,893,772 | part3:00-09 |
| `data/train-00020-of-00040-d2763ce5e7ab097f.parquet` | 485,840,572 | part3:00-09 |
| `data/train-00021-of-00040-fb98d35ab4e6ca66.parquet` | 481,503,283 | part3:00-09 |
| `data/train-00022-of-00040-c4f90a7435af5217.parquet` | 486,768,260 | part3:00-09 |
| `data/train-00023-of-00040-31db5fa16e24d32d.parquet` | 476,916,096 | part3:00-09 |
| `data/train-00024-of-00040-786ee9123ad04e52.parquet` | 476,369,248 | part3:00-09 |
| `data/train-00025-of-00040-369c096f8c7d7ab6.parquet` | 478,695,815 | part3:00-05,part4:06-09 |
| `data/train-00026-of-00040-709cf1a409a2698c.parquet` | 470,114,102 | part4:00-09 |
| `data/train-00027-of-00040-c99041dbf751516d.parquet` | 482,136,177 | part4:00-09 |
| `data/train-00028-of-00040-5e11f3d596cb0db3.parquet` | 479,733,494 | part4:00-09 |
| `data/train-00029-of-00040-988997614786b5b4.parquet` | 481,001,796 | part4:00-09 |
| `data/train-00030-of-00040-497df2d4082da46b.parquet` | 481,414,779 | part4:00-09 |
| `data/train-00031-of-00040-541a6ccf9f21093e.parquet` | 475,666,820 | part4:00-09 |
| `data/train-00032-of-00040-659aee4f72e8f525.parquet` | 479,080,857 | part4:00-09 |
| `data/train-00033-of-00040-0074f368f6733826.parquet` | 478,269,659 | part4:00-09 |
| `data/train-00034-of-00040-edcd109018ecaf95.parquet` | 480,767,961 | part4:00-01,part5:02-09 |
| `data/train-00035-of-00040-c8fd4fb1bb93114d.parquet` | 478,046,829 | part5:00-09 |
| `data/train-00036-of-00040-5d6d294fbed2af1b.parquet` | 478,462,733 | part5:00-09 |
| `data/train-00037-of-00040-cb1276b8824445cd.parquet` | 478,870,178 | part5:00-09 |
| `data/train-00038-of-00040-15a5fd14791741e4.parquet` | 482,197,874 | part5:00-09 |
| `data/train-00039-of-00040-f1a97fa690638b05.parquet` | 473,669,777 | part5:00-09 |
| `data/val-00000-of-00002-c4f2e391ee4aba11.parquet` | 403,698,375 | part5:00-07 |
| `data/val-00001-of-00002-7af5414a3b178949.parquet` | 403,728,505 | part5:00-07 |
| `dataset_infos.json` | 2,104 | part5 |

超過 49 MiB 的檔案切成 49 MiB 的分割檔（`檔名.part00`、`.part01`……）；分割檔超過 100 個的，編號用三位數（`.part000`……）。每個 repo 另外都有：

- `MANIFEST.tsv`：每個檔案的路徑、大小、SHA-256、核對方式、存放位置和 Hugging Face 下載網址。`stored_as` 的 `part2:007-016` 表示 part2 放 `.part007`–`.part016`。
- `SHA256SUMS`：合併後各檔案的 SHA-256。

## 各 repo 內容

| Repo | 內容 | 大小 |
|---|---|---|
| [part1](https://github.com/chihyu-wang-tsmc/coco-part1) | 10 個檔案（`README.md`～`train-00008-of-00040-7ad10a6d6b442ef9.parquet` part00～part04） | 4.10 GB |
| [part2](https://github.com/chihyu-wang-tsmc/coco-part2) | 10 個檔案（`train-00008-of-00040-7ad10a6d6b442ef9.parquet` part05～part09～`train-00017-of-00040-e2f542f29ca61356.parquet` part00） | 4.10 GB |
| [part3](https://github.com/chihyu-wang-tsmc/coco-part3) | 9 個檔案（`train-00017-of-00040-e2f542f29ca61356.parquet` part01～part09～`train-00025-of-00040-369c096f8c7d7ab6.parquet` part00～part05） | 4.09 GB |
| [part4](https://github.com/chihyu-wang-tsmc/coco-part4) | 10 個檔案（`train-00025-of-00040-369c096f8c7d7ab6.parquet` part06～part09～`train-00034-of-00040-edcd109018ecaf95.parquet` part00～part01） | 4.10 GB |
| [part5](https://github.com/chihyu-wang-tsmc/coco-part5) | 9 個檔案（`train-00034-of-00040-edcd109018ecaf95.parquet` part02～part09～`dataset_infos.json`） | 3.58 GB |

## 還原

全部 5 個都下載後，疊到同一個資料夾再合併分割檔：

```bash
for i in $(seq 1 5); do git clone --depth 1 https://github.com/chihyu-wang-tsmc/coco-part$i.git; done
mkdir -p coco-full
for i in $(seq 1 5); do cp -r coco-part$i/coco coco-full/; done
cp coco-part1/{MANIFEST.tsv,SHA256SUMS} coco-full/
cd coco-full
for p in $(find coco -name '*.part00' -o -name '*.part000'); do f=${p%.part*}; cat "$f".part* > "$f" && rm "$f".part*; done
sha256sum -c SHA256SUMS
```

合併後的 `coco/` 和 Hugging Face 上的檔案結構相同，可以用 `datasets.load_dataset("./coco")` 讀，或直接讀裡面的檔案。

|folder                    |augmen[^1]|rot[^2]|trans[^3]|t[^4]|factor  |rat[^5]|resize                 |flip             |shuf[^6]|type  |started            | recall/precision/F1 on subset1    |
|-------------------------:|:---------|:------|:--------|:----|:-------|:------|:----------------------|:----------------|:-------|:-----|:------------|:------------|
|v2_fonova100_high_res     |fonova        |xy     |[-2,2]   |-    |100(rnd) |-    |0.85,0.9,...,1.15(7)|-                |True    |memmap|2017-10-07/10:41:01| leakyrelunet: 0.775/0.311/0.44; with_tianchi: 0.751/0.458/0.569  |
|v2_fonova25_high_res      |fonova        |xy     |[-2,2]   |-    |25(rnd) |-    |0.85,0.9,...,1.15(7)|-                |True    |memmap|2017-10-07/00:33:27| leakyrelunet: 0.782/0.416/0.543; with_tianchi : 0.711/0.508/0.593 |
|v2_fonova7_high_res       |fonova        |xy     |[-2,2]   |-    |84 |-    |0.85,0.9,...,1.15(7)|['','x','y']        |True    |memmap|2017-10-06/14:39:06|  leakyrelunet: 0.449/0.710/0.550; with_tianchi: 0.597/0.66/0.627 h： 0.729/0.532/0.615 |
|tianchi_positive_samples  |none        |-     |[0,0]   |-    |1 |-    |- |-                |True    |memmap|2017-10-06/11:39:31| - |
|v2_downsampledC           |none      |-      |[0,0]    |-    |1       |8.0    |-                      |-                |True    |memmap|2017-10-04/15:46:19|  leakyrelu : 0.941/0.366/0.527 with_tianchi: 0.905/0.397/0.552 |
|v2_downsampledB           |none      |-      |[0,0]    |-    |1       |4.0    |-                      |-                |True    |memmap|2017-10-04/14:32:51|  leakyrelunet : 0.888/0.329/0.480; with_tianchi:  0.847/0.549/0.666  |
|v2_downsampledA           |none      |-      |[0,0]    |-    |1       |2.0    |-                      |-                |True    |memmap|2017-10-04/13:34:37|   leakyrelunet : 0.794/0.533/0.638 with_tianchi: 0.764/0.670/0.714 |
|v2_xyE                    |xy        |xy     |[-2,2]   |-    |25(rnd) |5.0    |0.85,0.875,...,1.15(13)|-                |True    |memmap|2017-10-05/00:12:44|  leakyrelunet: 0.869/0.472/0.612; with_tianchi: 0.882/0.568/0.691 |
|v2_xyD                    |xy        |xy     |[-2,2]   |-    |25(rnd) |10.0   |0.85,0.875,...,1.15(13)|-                |True    |memmap|2017-10-04/17:01:15|  leakyrelunet: 0.888/0.539/0.671; with_tianchi : 0.858/0.593/0.701  |
|v2_xyC                    |xy        |xy     |[-2,2]   |-    |25(rnd) |20.0   |0.85,0.875,...,1.15(13)|-                |True    |memmap|2017-09-30/03:37:10| leakyrelunet : 0.852/0.620/0.718 (epoch 8); with_tianchi: 0.817/0.617/0.703 (epoch 1) |
|v2_xyB                    |xy        |xy     |[-2,2]   |-    |50(rnd) |10.0   |0.85,0.875,...,1.15(13)|-                |True    |memmap|2017-09-29/20:50:12| leakyrelunet : 0.893/0.428/0.579 |
|v2_xyA                    |xy        |xy     |[-2,2]   |-    |100(rnd)|5.0    |0.85,0.875,...,1.15(13)|-                |True    |memmap|2017-09-29/14:57:07| leakyrelunet : 0.911/0.348/0.504 |
|v2_kokB                   |kok       |xy     |[-1,1]   |3    |36      |5.0    |-                      |['','x','y']     |True    |memmap|2017-09-29/10:03:35| simgplenet: 0.857/0.529/0.654; with_tianchi: 0.923/0.463/0.616 |
|v2_kokA                   |kok       |xy     |[-1,1]   |3    |42(rnd) |5.0    |-                      |['','x','y']     |True    |memmap|2017-09-29/08:52:17| learkyrelunet: 0.946/0.341/0.502; with_tianchi: 0.905/0.466/0.616 |
|v2_fonova7                |fonova    |xy     |[-2,2]   |-    |7(rnd)  |-      |0.85,0.9,...,1.15(7)   |['','x','y']     |True    |memmap|2017-09-25/20:59:43| simplenet : 0.544/0.613/0.576; with_tianchi leakyrelu: 0.776/0.540/0.637 |
|v2_fonova100              |fonova    |xy     |[-2,2]   |-    |100(rnd)|-      |0.85,0.9,...,1.15(7)   |['','x','y']     |True    |memmap|2017-09-25/14:25:35| simplenet : 0.763/0.330/0.461; with_tianchi leakyRelu: 0.917/0.367/0.525  |
|v2_nozflip_memmap_shuffled|nozflip   |xy     |[-4,4]   |4    |448     |-      |0.85,0.9,...,1.15(7)   |['','x','y','xy']|True    |memmap|2017-09-21/07:24:00|-  |
|v2_dice_memmap_shuffled   |dice      |dice   |[0,0]    |-    |504     |-      |0.85,0.9,...,1.15(7)   |['','x','y']     |True    |memmap|2017-09-20/16:12:38| simplenet : 0.911/0.451/0.603; with_tianchi leakyrelu: 0.941/0.345/0.505 |
|v2_none                   |none      |-      |[0,0]    |-    |1       |-      |-                      |-                |False   |memmap|2017-09-20/15:07:02| simplenet : 0.502/0.745/0.600 |
|none_raw                  |none      |-      |[0,0]    |-    |1       |-      |-                      |-                |False   |array |2017-09-19/05:33:30|-  |
|none_memmap               |none      |-      |[0,0]    |-    |1       |-      |-                      |-                |False   |memmap|2017-09-19/04:30:10|-  |
|nozflip_raw_shuffled      |nozflip   |xy     |[-4,4]   |4    |448     |-      |0.85,0.9,...,1.15(7)   |['','x','y','xy']|True    |array |2017-09-19/00:41:46|-  |
|nozflip_memmap_shuffled   |nozflip   |xy     |[-4,4]   |4    |448     |-      |0.85,0.9,...,1.15(7)   |['','x','y','xy']|True    |memmap|2017-09-18/19:47:01|-  |
|dice_raw_shuffled         |dice      |dice   |[0,0]    |-    |504     |-      |0.85,0.9,...,1.15(7)   |['','x','y']     |True    |array |2017-09-18/16:02:48|-  |
|dice_memmap_shuffled      |dice      |dice   |[0,0]    |-    |504     |-      |0.85,0.9,...,1.15(7)   |['','x','y']     |True    |memmap|2017-09-18/11:29:24|simplenet : 0.893/0.4/0.553 |
|non-augmented             |none      |-      |[0,0]    |-    |1       |-      |-                      |-                |False   |memmap|2017-09-18/10:10:58| simplenet : 0.573/0.801/0.668; with_tianchi: 0.627/0.861/0.726 |
|shuffled-augmented        |-         |xy     |-        |4    |448     |-      |0.85,0.9,...,1.15(7)   |['','x','y','xy']|-       |array |2017-09-15/16:21:54|-  |
|prepared                  |-         |dice   |-        |-    |504     |-      |0.85,0.9,...,1.15(7)   |['','x','y']     |-       |-     |2017-09-13/16:55:03 | simplenet : 0.940/0.227/0.366, with_tianchi: 0.923/0.354/0.512   |

(table was generated at 2017-10-05 08:17:38)

[^1]: augmentation
[^2]: rotate
[^3]: translate_limits
[^4]: translate
[^5]: ratio
[^6]: shuffled
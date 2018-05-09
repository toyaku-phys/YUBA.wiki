何も指定されていない場合、直径 0.5 のチューブとして出力されます。変更する場合は、
```
$ yuba input=input.dat output=output.dat mode=MODE Bond_SIZE=1.234
```
などと指定してください。

### 周期境界条件の指定
周期境界条件を考慮した描画は、Cell タグとの併用で可能となります。
何も指定されていない場合、自由境界として扱われます。
変更する場合は
```
$ yuba input=input.dat output=output.dat mode=MODE PBC=x,y,z
```
などと指定してください。
2方向に周期境界条件を考慮している場合は
```
$ yuba input=input.dat output=output.dat mode=MODE PBC=x,y
```
などと指定することで任意の設定が可能です。

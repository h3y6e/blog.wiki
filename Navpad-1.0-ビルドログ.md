date: 2022-03-15

遊舎工房様より提供していただいたNavpad 1.0のビルドログです。

---

## はじめに

本稿は遊舎工房ギルドの活動によるものです。
遊舎工房ギルドの詳細については以下を参照してください。

https://yushakobo.jp/news/2022/02/23/guild/

遊舎工房ギルド本部から[Navpad 1.0](https://shop.yushakobo.jp/products/3685?variant=42393049497831)と[Aluminum feetセット](https://shop.yushakobo.jp/products/3685?variant=42393049530599)を提供していただきました。ありがとうございます🙇

## Navpad 1.0の特徴

https://shop.yushakobo.jp/products/3685

このキーボードは、アルファベットや記号が打てる"普通の"キーボードとは違い、フルキーボードのnavigation clusterとnumpadのみを切り出したキーパッドです。  
自作キーボードでは40%や60%などのコンパクトなキーボードが好まれているように思うのですが、3DCG制作ソフトウェアなどではテンキー等を欲しくなることが多いです。
その時に使えそうですね。  
また、最近の自作キーボードキットにはよくあるロータリーエンコーダもちゃんと搭載可能なのが嬉しいです。

## ビルドガイド
ビルドガイドは以下になります。**作業の前に、必ず一読するようにしましょう。**

https://github.com/yushakobo/build-documents/blob/master/Navpad_10/readme.md

## 内容物の確認
まずは内容物の確認をします。不足があっても1週間以内であれば対応していただけるので、届いたら早めに確認しましょう。

今回はキーボードキットだけでなくAluminum feetセットもあるので、2つの袋があります。

![two_pouches](https://github.com/user-attachments/assets/a10e03a3-745c-4ab6-86ad-9eaed1aa31d9)


### キーボードキット
内容物は以下のようになっています。

![keyboard_kit](https://github.com/user-attachments/assets/0a135bdc-9e39-4e3d-9a7d-e26044d60e4f)

- PCB: 1枚
- トッププレート: 1枚
- ボトムプレート: 1枚
- ダイオード: 36個
- ProMicro: 1個
- ピンヘッダ: 2本
- タクトスイッチ: 1個
- M2 4mmネジ: 22本
- M2 7mmスペーサー: 9個
- M2 5mmスペーサー: 2個
- ゴム脚: 4個

Aluminum feetセットを使う場合、M2 7mmスペーサーは使用しません。

### Aluminum feetセット
内容物は以下のようになっています。

![aluminum_feet_kit](https://github.com/user-attachments/assets/80d63434-a18a-4092-b7b7-4d1c0af86ae2)

- M2 8mmスペーサー: 9個
- M4 6mmスリムヘッド小ねじ: 2個
- Anodized CNC Aluminum Feet: 1セット

この内、写真に写っている白いシールは使用しません。

## 自分で用意するもの
### 必須
- キースイッチ
今回は[Gateron Ink Blue](https://shop.yushakobo.jp/collections/all-switches/products/gateron-ink-switches?variant=37665670299809)を用いました。
何気にクリッキーな軸でキーボードを組むのは初めてです。

![gateron_ink_blue](https://github.com/user-attachments/assets/be1915a0-c824-4db2-a790-b4e094df40bf)

- キーキャップ
キーキャップには[DSA LightCycle - Freedom For The Users](https://shop.yushakobo.jp/products/dsa-lightcycle?variant=37665700970657)を使いました。
色合いがとても好きでお気に入りのキーキャップです。

![keycaps](https://github.com/user-attachments/assets/12c13207-9d80-4545-be37-1b3e087f00c8)

### オプション

- コンスルー: 2本
ProMicroの取り付けに用います。もげ対策済みProMicro[^もげMicro] とコンスルーが余っていたので今回はそれを用いました。

- スタビライザー 2Uサイズ: 3個
`0` キー、`+` キー、`Enter` キーを2Uで使うために必要です。
[MXスイッチ スタビライザー](https://shop.yushakobo.jp/products/a0500st?variant=37665699430561)を使いました。

![stab](https://github.com/user-attachments/assets/118d416c-848f-47c3-a113-281bd06ab4ed)

- LED（SK6812MINI-E）: 9個
[SK6812MINI-E](https://shop.yushakobo.jp/products/sk6812mini-e-10)です。
[SK68912MINI](https://shop.yushakobo.jp/products/sk6812mini-10)とのピン互換は無いので注意してください。

![led](https://github.com/user-attachments/assets/003ee3fb-e384-4ea1-b5c7-8b7b37e4f347)

- ロータリーエンコーダ: 1個
- ロータリーエンコーダ用ノブ: 1個

Amazonで適当に買ったやつを使いました。

~~~
[^もげMicro]: [もげ予防 - Self-Made Keyboards in Japan](https://scrapbox.io/self-made-kbds-ja/%E3%82%82%E3%81%92%E4%BA%88%E9%98%B2) を参照。
~~~

## 組み立て
### ダイオードのはんだ付け
付属のダイオードは表面実装ではなくリード線のあるものです。
向きを確認して差し込み、マスキングテープ等で固定します。

![diode](https://github.com/user-attachments/assets/511aa3fd-f5c2-42a5-be0f-9aa7f9c3a577)

![maskingtape](https://github.com/user-attachments/assets/cdbaaa15-5330-4b2b-8b9e-4e9727aff1ec)

はんだ付けをしていきます。

![solder_diodes](https://github.com/user-attachments/assets/a8761560-cf22-4fb8-af7f-3a34f6ab80aa)

全てのダイオードのはんだ付けが完了したら、リード線をペンチで取り除きます。
セロハンテープ等でリード線を纏めておけば、散らばることが無い為おすすめです。

![remove_lead_wire](https://github.com/user-attachments/assets/de69be00-58f5-4ed7-b357-7e77830e9c18)

### リセットスイッチのはんだ付け

基盤右上の `Reset` にタクトスイッチをはんだ付けします。

![reset_switch](https://github.com/user-attachments/assets/87986887-3dd7-44e6-a915-da34aeadc0ca)

### ProMicroの取り付け
前述したように、もげ対策済みProMicroが余っていたのでそれを付けます。コンスルーを用いているので差し込むだけです。

![promicro](https://github.com/user-attachments/assets/c4126127-a05a-4d77-9f8e-df8fa96dc233)

### LEDのはんだ付け

はんだごてを270℃以下に設定し、LEDを取り付けます。
今まで[SK6812MINI](https://shop.yushakobo.jp/products/sk6812mini-10/)などの足が無いものを扱っていた為、足付きのはんだ付けのしやすさに驚きました。

また、LEDが正常に動作するかを確認するため、この段階でファームウェアを書き込みます。今回は[QMK Toolbox](https://github.com/qmk/qmk_toolbox)を用いました。

![qmk_toolbox](https://github.com/user-attachments/assets/5a7c5607-30a3-4963-824c-451dd1fba212)

![check_leds](https://github.com/user-attachments/assets/3a02f925-ce31-4deb-bbc0-413961ebe5a4)

### プレートの準備

ProMicroカバーとロータリーエンコーダカバーを外します。

![plate](https://github.com/user-attachments/assets/3838ac8f-9c5c-46f1-a53f-786462d83556)

### キースイッチ、ロータリーエンコーダの取り付け

Gateron Ink Blueを取り付けます。  
`0` キー、`+` キー、`Enter` キーを2Uで使う為、スタビライザーも用意します。

![set_keyswitches](https://github.com/user-attachments/assets/c7a5f45d-84f4-42e1-8bbf-98ade638af66)

スタビライザーをルブして、取り付けます。

![lub](https://github.com/user-attachments/assets/b52ff827-6a58-41dc-ba9d-5d6b482354fc)

ロータリーエンコーダとキースイッチをはんだ付けします。

![rotary_encoder](https://github.com/user-attachments/assets/8ef73f6e-5aa6-47a0-883f-f8f50e40c09b)

![soldering](https://github.com/user-attachments/assets/c33286c5-3c8e-44c8-afd0-211463bb7375)

### ProMicroカバーの取り付け

![cover_mounting](https://github.com/user-attachments/assets/a43ec066-d8a2-444c-bdb4-7e86ba1fa09b)

### ボトムプレート、Aluminum feetの取り付け

今回は[チルト用Aluminum feetセット](https://shop.yushakobo.jp/products/3685?variant=42393049530599)を使用します。

ビルドガイドは以下になります。

https://github.com/yushakobo/build-documents/blob/master/Navpad_10/formore/aluminum_feet.md

![bottom_plate](https://github.com/user-attachments/assets/a3f698f2-0d0e-4ab9-a2cd-8f862aabdd36)

![aluminum_feet](https://github.com/user-attachments/assets/867b1e41-903e-4277-bd5c-19bd62e3f057)


## 完成

![kansei](https://github.com/user-attachments/assets/4aa3859d-57ae-4e41-a727-d1163f9fdb00)

![navpad_10_rev1_red](https://github.com/user-attachments/assets/cee071cb-d275-4384-92ad-458481aa8844)

キーキャップ、キースイッチが青系なのでいい感じに収まったのではないかと思います。

ロータリーエンコーダで音量を調節出来るの便利ですね。次組むキーボードはロータリーエンコーダ付きのものにしようかな。

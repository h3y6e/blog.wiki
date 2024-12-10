---
title: 誰得なAtomのSyntax themeを作った
date: 2019-12-23
---

Atomは好きですか？ライトテーマは好きですか？Juliaは好きですか？

この記事は [CAMPHOR- Advent Calendar](https://advent.camph.net/) 2019の23日目の記事です

22日目の記事は[kazbno](https://twitter.com/kazbno)氏による[Verilogでミニプロセッサを実装してみた](http://kaz7890.hatenablog.com/entry/simple-riscv)でした

3日後に卒論の中間発表ですが進捗が無くてとても辛いです

今回は最近研究の合間にぼちぼち作っているAtomのSyntax themeの話をします

![light-owl-syntax](https://github.com/user-attachments/assets/f4567857-e9f3-47f9-9623-4f9b402dd020)

## 経緯
#### Atomとの出会い、そして別れ
皆さん、Atom使っていますか？  

「皆さん◯◯使っていますか」構文は多くの記事で見られ、僕も利用しますが、◯◯が使われていない前提で利用するのは初めてです  

僕がAtomに初めて出会ったのは3年前、京大マイコンクラブ（KMC）の新歓でインストールした時でした  
その後様々なテキストエディタの存在を知り、色々と（Sublime Text 3/Spacemacs/SpaceVim/NeoVim/etc...）手を出してはいましたが、Atomへの慣れと信仰心から何らかの形で使い続けていました

https://twitter.com/h3y6e/status/1065872335108956161

(ちなみにこのSyntax themeは[Flatwhite](https://atom.io/themes/flatwhite-syntax)というもので、foreground colorを変えるのではなくbackground colorを変えるので文書作成に最適です)

**テキストエディタとしては絶望的に遅い**と言われているAtomですが、不必要なコアパッケージをVisableする等の工夫をすれば速度面でも問題はない…と思っていた時期も僕にはありました。**VSCodeを使い始めるまでは。**

#### Light Owlに一目惚れした
皆さん、ライトテーマ使っていますか?

VSCodeで一目惚れしてからずっと使っているテーマに[Light Owl](https://github.com/sdras/night-owl-vscode-theme/#light-owl)があります。名前の通り、ダークテーマである[Night Owl](https://github.com/sdras/night-owl-vscode-theme)のライトテーマ版なのですが、これは沢山の[他の環境](https://github.com/sdras/night-owl-vscode-theme#other-versions)（テキストエディタだけでなく、端末エミュレータやAlfred, Slack等にも）に移植されるほど人気のあるテーマです。

この記事も勿論VSCode + Light Owlで書いています

![vscode-light-owl](https://github.com/user-attachments/assets/f03f7164-8f64-4edd-a985-bda520c51e12)

#### Atomを再び使い始めた
皆さん、Julia使っていますか？

何故AtomのSyntax themeを作っているのかと言うと、[**Juno**](https://junolab.org/)というAtom上に構築されたJuliaのIDEを使い始めたからです    
Julia自体は以前から使っておりJunoの存在も認知していたのですが、主に数値計算にJuliaを利用していたためエディタにはJupyter Notebook（及びJupyter Lab）を用いていました  

2019/11/29に開催された[JuliaTokyo #10](https://juliatokyo.connpass.com/event/153435/)で、CAMPHOR-のコアメンバーでありJunoのメンテナである[aviatesk](https://twitter.com/kdwkshh)氏によるトークを聞いて、その便利さに感動しJunoを使い始めました  

先程Night Owlは他の環境に移植されていると言いましたが、Atomも例外ではなく[Night Owl Vs Code](https://atom.io/themes/night-owl-vs-code-syntax)というSyntax themeが作られています  

しかしLight OwlはAtomに移植されていないようだったので、作ることにしました

## Syntax themeの作り方
公式ドキュメントがあるのでこれを見れば良いです  
[Creating a Theme --- Creating a Syntax Theme](https://flight-manual.atom.io/hacking-atom/sections/creating-a-theme/#creating-a-syntax-theme)

...これだけで終わるのはあれなので、少し補足をします  

#### 作成開始時
`Cmd+Shift+P` でコマンドパレットを表示し "Package Generator: Generate Syntax Theme" を選択すれば、`~/.atom/packages/` にシンボリックリンクの貼られたフォルダが作成されSyntax themeの作成を開始することが出来ます  
しかし必要最低限の構成しか記述されていないので、この方法で真面目に作ろうとすると大変だと思います  

1からSyntax themeを作成する場合でも、信頼出来る既存テーマをベースにして作成するほうが楽に感じました。僕はAtomのコアテーマである[One Light](https://github.com/atom/atom/tree/master/packages/one-light-syntax)を参考にして作成しています  

`~/.atom/packages/` にシンボリックリンクを貼るにはリポジトリ直下で以下を実行します
```shell
$ apm link
```

#### シンタックスハイライト用テストコード
言語毎のルールを作成する際などに役に立つのが[このリポジトリ](https://github.com/atom/language-examples)です

Atomにバンドルされている全ての言語のシンタックスハイライト用のテストコードがAtom公式で用意されています

Syntax themeの開発は、以下が基本の流れになると思います

1. [atom/language-examples](https://github.com/atom/language-examples)をcloneしておく
2. Atomのコマンドパレットから"Application: Open Dev"を選択し、cloneしたフォルダをDev Modeで開く
3. コマンドパレットから"Window: Toggle Dev Tools"を選択し、Developer Toolsを開く
4. フロントエンド開発をするようにStylesを確認しながら色を決めていく

![dev-mode](https://github.com/user-attachments/assets/05bd874a-1982-46a0-abbe-b319fe453302)

#### 色可視化
色の可視化とサジェストに[Pigments](https://atom.io/packages/pigments)というパッケージが便利です

Lessの変数にも対応していてかなり使いやすいです

![pigments](https://github.com/user-attachments/assets/b598e24f-4d6c-44e1-a58f-bb1bf7f8a0fd)

しかし、Atomが重くなるという問題があるのでSyntax themeの作成が一段落したら消したいです...

## できたもの
**Light Owl Syntax theme for Atom** という完全に俺得なSyntax themeが完成しました

[light-owl-syntax](https://github.com/h3y6e/light-owl-syntax)

JavaScriptだとこんな感じ。

![atom-screenshot](https://github.com/user-attachments/assets/1eb28566-d861-4914-8ab7-37211d1cef5f)

比較としてVSCodeのLight Owlも載せておきます  
AtomとVSCodeではシンタックスハイライトの規則が異なる為、完全な移植は出来ませんが可能な限り忠実に移植出来ていると思います

![vscode-screenshot](https://github.com/user-attachments/assets/6175e044-4e79-4b5c-ae28-d9b9fb01cec2)

この記事を書いている時点でサポートしている言語は、以下のとおりです。

- Julia
- Python
- JavaScript
- TypeScript
- CSS
- Less
- GitHub Markdown

勿論、他の言語も汎用的なルールによって着色はされます

![gfm-less-python-js-screenshot](https://github.com/user-attachments/assets/0f65c710-ca8d-446a-ba01-418c50546293)

## まとめ
自分が利用している道具が自分の手によって改善されるという体験は気持ちがいいですね  
まだ移植作業は終了していませんが、Atomを使っていて且つライトテーマが好きだという人は是非使ってみて下さい

https://atom.io/themes/light-owl-syntax

### あとがき
macOSでJunoを使うとブレークポイントの赤丸が切れてしまう現象が気になっていたので、Light Owl Syntaxにその修正コードを入れようかと考えていたのですが、aviatesk氏が[atom-ink](https://github.com/JunoLab/atom-ink)にPR送ったら？と提案してくれたので初めてのOSSコミットをしました。ありがとうございます。

![atom-ink](https://github.com/user-attachments/assets/d4e014f2-b8ea-4926-be62-4e43cf85d133)

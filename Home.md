# はじめに
指摘して頂いたことを整理して今後にいかすためのページです。<br>
今後忘れないように『コード規約』と出来るものは『コード規約』に残していくつもりです。<br>
タイトルでは少し判断し難いものに関しては他ページで詳細を書いていくようにします。<br>
極力パッと全体を見渡せるようなページ作りにしていきたいと思っています。<br>

## コード規約

* **継承されていないclassには`final`をつける** [[規約1詳細](https://github.com/sachiko-kame/architecture_iOS/wiki/%E8%A6%8F%E7%B4%841%E8%A9%B3%E7%B4%B0)]<br>
×　class ViewController: UIViewController<br>
○　final class ViewController: UIViewController<br>

* sample2
* sample3
* sample4

## その他の決め事

* sample1
* sample2
* sample3
* sample4

## 指摘まとめ

* [継承されていないクラスには何も考えずに final を](https://github.com/sachiko-kame/architecture_iOS/issues/2#issuecomment-615156229)
* [変更しないプロパティは var でなく let に](https://github.com/sachiko-kame/architecture_iOS/issues/2#issuecomment-615158822)
* [UI部品はできる限りInitialization Closureを使って初期化](https://github.com/sachiko-kame/architecture_iOS/issues/2#issuecomment-615159519)
* [https://github.com/sachiko-kame/architecture_iOS/issues/2#issuecomment-615161492](2つのことを行っているので、メソッドを分ける)
* [Viewに分岐（if, switch）を入れたくない](https://github.com/sachiko-kame/architecture_iOS/issues/2#issuecomment-615303338)
* [MVPだったらView以外で import UIKit するのはよくないです。import Foundation で](https://github.com/sachiko-kame/architecture_iOS/issues/2#issuecomment-615304446)
* [numberOfItems より普通に itemCount](https://github.com/sachiko-kame/architecture_iOS/issues/2#issuecomment-615305231)
* [@IBOutlet や @IBAction には基本 private を付けて、外部からのアクセスを防ぐと、UIが外から変更されないことが保証](https://github.com/sachiko-kame/architecture_iOS/issues/2#issuecomment-615319787)
* [ここでcellに分岐が入るのが気になり](https://github.com/sachiko-kame/architecture_iOS/issues/2#issuecomment-615320795)
* [get○○() はゲッターにしか付けたくないので、 loadItem() や fetchItem() など](https://github.com/sachiko-kame/architecture_iOS/issues/2#issuecomment-615324641)
* [get○○() はゲッターにしか付けたくないので、 loadItem() や fetchItem() などのほうがいい](https://github.com/sachiko-kame/architecture_iOS/issues/2#issuecomment-615358242)
* [DispatchQueue.main.asyncはViewで](https://github.com/sachiko-kame/architecture_iOS/issues/2#issuecomment-615531652)
* [setRead() は get○○() と同様の理由でよくないです！
read というプロパティにセットするセッターに見えるので、 setupForRead() のようにするといい](https://github.com/sachiko-kame/architecture_iOS/issues/2#issuecomment-615639849)
* [if isRead == true {} は if isRead {} のように](https://github.com/sachiko-kame/architecture_iOS/issues/2#issuecomment-615668658)
* [プロジェクトによって使っているCocoaPodsのバージョンが異なるため、Bundlerで管理する必要があり](https://github.com/sachiko-kame/architecture_iOS/issues#issue-405436262)
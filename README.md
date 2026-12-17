# XamDiagram – DiagramNode の EditTemplate を C# で設定する

XamDiagram の `DiagramNode` の `EditTemplate` を、XAML ではなく C# のコードで設定するサンプルです。
`FrameworkElementFactory` で StackPanel、TextBox、Grid を組み立てて `DataTemplate` にし、ノードの `EditTemplate` に代入します。TextBox の `Text` は、親の `DiagramNode` の `Content` に双方向でバインドします。

詳しい解説は、KB 記事「[XamDiagram – DiagramNode の EditTemplate を C# で設定する](https://kb.jp.infragistics.com/?p=6495)」を参照してください。

## ポイント

- [MainWindow.xaml.cs](XamDiagram_Node_EditTemplate/MainWindow.xaml.cs): `diagram_Loaded` で `EditTemplate` を組み立てて、最初のノードに設定しています。TextBox の `Loaded` では、フォーカスを当てて全選択します。
- [MainWindow.xaml](XamDiagram_Node_EditTemplate/MainWindow.xaml): ノードと接続線の定義です。同じ内容の XAML による設定は、コメントアウトして残してあります。

## 実行方法

Visual Studio でソリューション `XamDiagram_Node_EditTemplate.sln` を開いて実行してください。
ターゲットフレームワークは .NET Framework 4.8 で、Infragistics WPF 20.2 のアセンブリ (`InfragisticsWPF4.Controls.Charts.XamDiagram.v20.2` など) を参照しています。リポジトリにはアセンブリを含めていないので、Infragistics WPF をインストールしてから参照を解決してください。作成時点の版のまま保存してあります。

## ライセンス

このリポジトリは Unlicense で公開されています。詳細は [LICENSE](LICENSE) を参照してください。

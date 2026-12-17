# IgbDoughnutChartでスライスの色を指定する

IgbDoughnutChart の各スライスに、指定した色を付けるサンプルです。
`IgbDoughnutChart` の中に置いた `IgbRingSeries` の `Brushes` プロパティに、色の名前を空白区切りで並べると、スライスに順番に色が割り当てられます。

詳しい解説は、KB 記事「[IgbDoughnutChartでスライスの色を指定する](https://kb.jp.infragistics.com/?p=9723)」を参照してください。

## ポイント

- [App.razor](App.razor): `IgbRingSeries` の `Brushes` に `red blue yellow green purple` を指定して、スライスの色を決めています。データは、会社ごとのシェアを表す `CompanyMarketSharesItem` のリストです。

## 実行方法

.NET SDK が必要です (`BlazorAppIG.csproj` のターゲットフレームワークは net11.0)。以下のコマンドで実行できます。

```powershell
dotnet run
```

## ライセンス

このリポジトリは Unlicense で公開されています。詳細は [LICENSE](LICENSE) を参照してください。

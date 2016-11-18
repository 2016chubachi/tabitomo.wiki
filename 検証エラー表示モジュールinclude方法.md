エラーメッセージ表示エリアが必要のページのerbファイルに下記のコードを追加する、
原則最上部に追加してください。

```rb
<% content_for :error_messages do %>
  <!-- エラーメッセージの表示エリアをレンダリング-->
  <%= render partial: "shared/error", locals: {obj: @booking} %>
<% end %>
```

パラメータ名は：obj　で固定
パラメータ値は：エラーを持っているインスタンス変数
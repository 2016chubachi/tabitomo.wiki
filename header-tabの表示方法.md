header tabを表示したいページのerbファイル下記のコードを追加、どこに追加してもいいですが、原則最上部に追加してください。

```rb
<% content_for :main_header do %>
  <!-- タブページレンダリングの際、選択したいタブのidを渡す[booking,in_message,out_message,profile]-->
  <%= render partial: "shared/tab_header", locals: {tab_id: 'booking'} %>
<% end %>
```

tab_idに設定する値が、カレントタブにしたいタブのidを設定する
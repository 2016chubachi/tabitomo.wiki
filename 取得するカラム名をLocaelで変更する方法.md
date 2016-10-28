send メソッドを使うとできます。


2重引用符（"）の中の#で囲んだ変数は値に変換されます。

例
```rb
  <% if @UserReview.booking.present? %>
    <% @UserReview.booking.booking_schedules.order(:traveler_date).each do |i| %>
      <tr>
        <td><%= i.city_master.send("text_#{I18n.locale}") %></td>
      </tr>
    <% end %>
  <% end %>
```
参考
[Railsでメソッド名を文字列から作る方法](http://qiita.com/nsatohiro/items/583385b7c2c7dea41e87)


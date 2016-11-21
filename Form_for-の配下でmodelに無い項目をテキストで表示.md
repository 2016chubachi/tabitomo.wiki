Form_for の配下でmodelに無い項目をf.text_field で表示しようとすると、methodが無いと怒られる。
その場合は、text_field_tagを使うと良い

例

```rb
 <%= text_field_tag "last_name" , @booking.traveler.member.last_name, disabled:true, class: "form-control" %>
```

参考

http://api.rubyonrails.org/classes/ActionView/Helpers/FormTagHelper.html#method-i-text_field_tag

http://easyramble.com/text-field-tag-default-value.html

## １．NG

`<%= f.select :city, @city_masters.map{|t| [t.send("text_#{I18n.locale}"), t.id]},include_blank: true,class: "form-control" %>`

## ２．OK

`<%= f.select :city, @city_masters.map{|t| [t.send("text_#{I18n.locale}"), t.id]},{include_blank: true},{class: "form-control"} %>`

ポイントは二つの{}、片方だけHASHにしてもダメ。

１個目はOPTIONだと思う

２個目はHTMLだと思う


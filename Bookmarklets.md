Welcome to the bookmarklets wiki!


MInha ideia aqui é disponibilizar atalhos nos favoritos do seu Browser que executa ações como criar QR Code, Rastrear algo em algum currier e etc...

Clique com o botão direito no link e selecione a opção de salvar nos favoritos, ele vai criar um favorito no seu browser que tem 2 ações que são elas:

Ao estar em uma pagina e clicar no atalho ele vai criar um QR-Code com a URL da pagina aberta, se você selecionar algum texto na pagina ele vai criar um QR-Code do texto selecionado.

Não tem redirecionamento, cria o QR-Code direto para sua URL Escolhida.

[teste](HTTP://WWW.UOL.COM.BR)
[QR-Code](javascript:%20var%20t=((window.getSelection&&window.getSelection())||(document.getSelection&&document.getSelection())||(document.selection%20&&document.selection.createRange&&document.selection.createRange().text));%20if(t!='')%20{location.href='https://web.archive.org/web/20120124201650/http://chart.apis.google.com/chart?cht=qr&chl=%20%27+t+%27&chs=250x250%27;}%20else%20{location.href=%27https://web.archive.org/web/20120124201650/http://chart.apis.google.com/chart?cht=qr&chl=%27+escape(location.href)+%27&chs=250x250%27;};)

`javascript:%20var%20t=((window.getSelection&&window.getSelection())||(document.getSelection&&document.getSelection())||(document.selection%20&&document.selection.createRange&&document.selection.createRange().text));%20if(t!='')%20{location.href='https://web.archive.org/web/20120124201650/http://chart.apis.google.com/chart?cht=qr&chl=%20%27+t+%27&chs=250x250%27;}%20else%20{location.href=%27https://web.archive.org/web/20120124201650/http://chart.apis.google.com/chart?cht=qr&chl=%27+escape(location.href)+%27&chs=250x250%27;};`

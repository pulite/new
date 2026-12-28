web版
1.[web](https://pulite.github.io/new)にアクセスする

web dt版
1.
```
data:text/html,<script>fetch("https://raw.githubusercontent.com/pulite/new/refs/heads/main/index.html?t="+Date.now()).then(r=>r.text()).then(h=>{document.open();document.write(h);document.close();})</script>
```
をurl欄にペーストする

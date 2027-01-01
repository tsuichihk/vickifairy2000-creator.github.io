# 崔記網站使用說明

網站檔案全部屬於你，不需要月費建站服務。建議放在 GitHub Pages：公開的專案可以免費使用，改完文章網站會自動更新。

## 公開上線

檔案已經放在這個儲存庫，目前是私人的，還沒有公開網址。要公開時：

1. 先改 GitHub 帳號名稱（Settings → Account → Change username），帳號名稱會出現在網址裡。
2. 到這個儲存庫的 Settings → General，把 Repository name 改成「新帳號名稱.github.io」。
3. 同一頁最下面 Danger Zone → Change visibility，改成 Public。公開後，所有檔案任何人都看得到。
4. Settings → Pages，Branch 選 main，按 Save。
5. 等幾分鐘，網站就會在 https://新帳號名稱.github.io 出現。

之後想用自己的網址（例如 .com 或 .tw），要另外付網域年費，再到 Settings → Pages 的 Custom domain 設定。

## 改文章

1. 在 GitHub 打開 _posts 資料夾，點要改的文章。
2. 按右上角的鉛筆圖示，改完按 Commit changes。公開上線後，網站會在幾分鐘內自動更新。

檔案最上面兩條 --- 中間是標題（title）、列表上的簡介（summary）和封面照片（image），下面就是內文。

- 段落之間空一行。
- 小標題：行首加「## 」。
- 放照片：先把照片上傳到 images 資料夾，再寫 ![照片說明](images/檔名.jpg)

## 新增文章

在 _posts 按 Add file → Create new file，檔名用「日期-英文名稱.md」，例如 2027-01-05-soup.md，內容照這個格式：

    ---
    title: "文章標題"
    summary: "一句簡介"
    image: 照片檔名.jpg
    ---
    內文從這裡開始。

## 還沒公開的文章

下面四篇已經放在 _posts，但網站上看不到。寫好內文後，刪掉「published: false」那一行就會公開：

- 叉燒的秘密
- 辣油的秘密
- 蔥油是什麼
- 鑊氣與炒河粉

## 改營業時間、地址、連結

改 _data/shop.yml，全站會一起更新。

## 改其他頁面

- 崔記的故事：about.md
- 訂位與交通：visit.md
- 隱私權政策：privacy.md
- 首頁：index.html

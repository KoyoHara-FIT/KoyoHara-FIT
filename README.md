<!-- ===================== Header ===================== -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:1a1b27,50:24283b,100:7aa2f7&height=220&section=header&text=Koyo%20Hara&fontSize=64&fontColor=ffffff&fontAlignY=36&desc=Computer%20Vision%20%26%20Machine%20Learning%20Developer&descAlignY=58&descSize=20&animation=fadeIn" width="100%" alt="header"/>
</p>

<p align="center">
  <a href="https://github.com/KoyoHara-FIT">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1000&color=7AA2F7&center=true&vCenter=true&width=640&lines=%E5%8E%9F+%E5%BA%B7%E9%99%BD+%2F+Koyo+Hara;Computer+Vision+%26+Explainable+AI;Human-guided+Attention+Editing+for+ABN;Fukuoka+Institute+of+Technology" alt="typing"/>
  </a>
</p>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=KoyoHara-FIT&label=Profile%20views&color=7aa2f7&style=for-the-badge" alt="profile views"/>
  <a href="https://github.com/KoyoHara-FIT?tab=followers"><img src="https://img.shields.io/github/followers/KoyoHara-FIT?label=Followers&style=for-the-badge&color=bb9af7&logo=github" alt="followers"/></a>
  <img src="https://img.shields.io/badge/Location-Fukuoka%2C%20Japan-9ece6a?style=for-the-badge&logo=googlemaps&logoColor=white" alt="location"/>
</p>

---

## 👋 About Me / 自己紹介

- 🎓 福岡工業大学大学院 情報工学専攻 在籍<br/>
  Graduate student, Department of Information Engineering, Fukuoka Institute of Technology
- 🔬 研究テーマ：Attention Branch Network（ABN）のアテンションを人手で編集し、分類精度と判断根拠の妥当性を高める手法<br/>
  Research: Improving the accuracy and interpretability of ABN through human-guided attention editing
- 📝 国際会議 ICIIT 2027 に論文投稿中<br/>
  Paper submitted to ICIIT 2027
- 🌏 学部時代に福岡工業大学 GCP（Global Challenge Program）に参加。ハワイ研修、シンガポール渡航（約3週間）を経験<br/>
  Joined FIT's Global Challenge Program, with study trips to Hawaii and Singapore (about 3 weeks)
- 📍 Fukuoka, Japan

---

## 🔬 Research / 研究

約200枚の画像に濃淡付きのアテンションを人手で描き込み、それを学習した「先生役モデル」で全学習画像にマスクを広げることで、少ない人手コストで ABN の精度とアテンションを改善します。

With only about 200 human-edited attention maps, a teacher model propagates attention masks to the entire training set, improving both ABN accuracy and attention quality at low annotation cost.

```mermaid
flowchart LR
    A["学習画像<br/>Training images"] --> B["約200枚を人手でアテンション編集<br/>Human-edited attention, ~200 images"]
    B --> C["先生役モデル<br/>Teacher model"]
    C --> D["全学習画像へマスクを展開<br/>Propagate masks to all images"]
    D --> E["ABN を再学習<br/>Fine-tune ABN"]
    E --> F["精度とアテンションの改善<br/>Better accuracy and attention"]
```

---

## 🚀 Projects / プロジェクト

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/KoyoHara-FIT/human-guided-attention-editor">
        <img src="https://github-readme-stats.vercel.app/api/pin/?username=KoyoHara-FIT&repo=human-guided-attention-editor&theme=tokyonight&hide_border=true" alt="human-guided-attention-editor"/>
      </a>
    </td>
    <td width="50%" valign="top">
      <h3>🧠 <a href="https://github.com/KoyoHara-FIT/human-guided-attention-editor">Human-Guided Attention Editor</a></h3>
      <p>ABN モデル向けの人手アテンション編集ツール兼モデルビューア<br/>
      Human-guided attention editor and model viewer for ABN models</p>
      <ul>
        <li>Dead channel の抽出 / Dead channel extraction</li>
        <li>ゼロマスキングによる検証 / Zero-masking verification</li>
        <li>編集結果を使ったファインチューニング / Fine-tuning with edited attention</li>
        <li>ResNet101 × Stanford Dogs で検証 / Tested with ResNet101 on Stanford Dogs</li>
      </ul>
      <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch"/>
      <img src="https://img.shields.io/badge/PyQt5-41CD52?style=flat-square&logo=qt&logoColor=white" alt="PyQt5"/>
      <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python"/>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/KoyoHara-FIT/shift-schedule-excel">
        <img src="https://github-readme-stats.vercel.app/api/pin/?username=KoyoHara-FIT&repo=shift-schedule-excel&theme=tokyonight&hide_border=true" alt="shift-schedule-excel"/>
      </a>
    </td>
    <td width="50%" valign="top">
      <h3>📅 <a href="https://github.com/KoyoHara-FIT/shift-schedule-excel">Shift Schedule Excel</a></h3>
      <p>アルバイト先の紙のシフト表を置き換える Excel 管理ファイル<br/>
      An Excel workbook that replaces the paper shift schedule at my part-time job</p>
      <ul>
        <li>マクロなし・追加費用なしで、無料版 Excel でも動作 / Works on free Excel, no macros, no extra cost</li>
        <li>プルダウン入力で手入力を削減 / Dropdown input to minimize manual typing</li>
        <li>15日区切りの表と、週（日〜土）ごとの勤務時間集計 / Half-month sheets with weekly (Sun–Sat) hour totals</li>
        <li>PC に不慣れな人でも使え、他店舗にも展開できる設計 / Designed for non-technical users and reusable across stores</li>
      </ul>
      <img src="https://img.shields.io/badge/Excel-217346?style=flat-square&logo=microsoftexcel&logoColor=white" alt="Excel"/>
    </td>
  </tr>
</table>

---

## 🛠️ Tech Stack / 技術スタック

<p align="center">
  <img src="https://skillicons.dev/icons?i=py,pytorch,opencv,qt,vscode,windows,git,github&perline=8" alt="tech stack"/>
</p>

| 分野 / Area | 技術 / Tools |
| --- | --- |
| 言語 / Language | ![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white) |
| 機械学習・画像処理 / ML & CV | ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white) ![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white) |
| GUI | ![PyQt5](https://img.shields.io/badge/PyQt5-41CD52?style=for-the-badge&logo=qt&logoColor=white) |
| 業務改善 / Productivity | ![Excel](https://img.shields.io/badge/Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white) |
| 開発環境 / Tools | ![VS Code](https://img.shields.io/badge/VS%20Code-007ACC?style=for-the-badge&logo=visualstudiocode&logoColor=white) ![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white) ![Windows](https://img.shields.io/badge/Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white) |

---

## 📊 GitHub Stats

<p align="center">
  <img height="170" src="https://github-readme-stats.vercel.app/api?username=KoyoHara-FIT&show_icons=true&theme=tokyonight&hide_border=true&count_private=true&include_all_commits=true" alt="GitHub stats"/>
  <img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=KoyoHara-FIT&layout=compact&theme=tokyonight&hide_border=true&langs_count=6" alt="Top languages"/>
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com?user=KoyoHara-FIT&theme=tokyonight&hide_border=true" alt="GitHub streak"/>
</p>

<p align="center">
  <img width="100%" src="https://github-readme-activity-graph.vercel.app/graph?username=KoyoHara-FIT&theme=tokyo-night&hide_border=true&area=true" alt="Activity graph"/>
</p>

---

## 📫 Contact / 連絡先

<p align="center">
  <a href="https://github.com/KoyoHara-FIT"><img src="https://img.shields.io/badge/GitHub-KoyoHara--FIT-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/></a>
  <a href="mailto:mfm26113@bene.fit.ac.jp"><img src="https://img.shields.io/badge/Email-mfm26113%40bene.fit.ac.jp-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
  <!-- 使うものだけコメントを外し、URL を差し替えてください / Uncomment and replace the URLs you want to show -->
  <!-- <a href="https://www.linkedin.com/in/your-id/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a> -->
  <!-- <a href="https://x.com/your-id"><img src="https://img.shields.io/badge/X-000000?style=for-the-badge&logo=x&logoColor=white" alt="X"/></a> -->
  <!-- <a href="https://qiita.com/your-id"><img src="https://img.shields.io/badge/Qiita-55C500?style=for-the-badge&logo=qiita&logoColor=white" alt="Qiita"/></a> -->
  <!-- <a href="https://zenn.dev/your-id"><img src="https://img.shields.io/badge/Zenn-3EA8FF?style=for-the-badge&logo=zenn&logoColor=white" alt="Zenn"/></a> -->
</p>

<!-- ===================== Footer ===================== -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:7aa2f7,50:24283b,100:1a1b27&height=120&section=footer" width="100%" alt="footer"/>
</p>

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0B0B0F,100:4A3608&height=210&section=header&text=ROUH%20IPTV&fontSize=66&fontColor=E8C877&fontAlignY=36&desc=%D8%B1%D9%88%D8%AD%D9%8C%20%D8%B5%D9%8F%D9%86%D8%B9%D8%AA%20%D9%84%D8%AA%D9%8F%D8%B4%D8%A7%D9%87%D8%AF&descSize=22&descAlignY=60" width="100%" alt="ROUH IPTV — روحٌ صُنعت لتُشاهد"/>

### جميع مواقع الأفلام والمسلسلات بدون إعلانات، مع مشغّل IPTV مدمج

<img src="docs/menus.svg" width="720" alt="أجنبي · تركي · آسيوي · أنمي · مباريات"/>

</div>

---

<div align="center">

## ⬇️ التحميل

<img src="https://img.shields.io/badge/Apple-0B0B0F?style=for-the-badge&logo=apple&logoColor=E8C877" alt="Apple" height="28"/> <img src="https://img.shields.io/badge/Android-0B0B0F?style=for-the-badge&logo=android&logoColor=E8C877" alt="Android" height="28"/> <img src="https://img.shields.io/badge/Windows-0B0B0F?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZmlsbD0iI0U4Qzg3NyIgZD0iTTMgNS41IDEwLjUgNC40djcuMUgzek0xMiA0LjIgMjEgM3Y4LjVoLTl6TTMgMTNoNy41djcuMUwzIDE5ek0xMiAxM2g5djguNWwtOS0xLjJ6Ii8%2BPC9zdmc%2B" alt="Windows" height="28"/>

<br/>

<a href="https://wu3x.github.io/rouh-iptv-releases">
  <img src="https://img.shields.io/badge/DOWNLOAD-E8C877?style=for-the-badge&logo=download&logoColor=0B0B0F&labelColor=E8C877&color=E8C877" alt="DOWNLOAD" width="320" height="52"/>
</a>

</div>

---

<div align="center">

## 🎬 من داخل التطبيق

<img src="docs/app-preview.GIF" width="640" alt="معاينة تطبيق روح"/>

</div>

---

## مميزات التطبيق

- **66 موقعاً للمسلسلات والأفلام** — يشمل مواقع المسلسلات والأفلام بدون إعلانات وبشكل مجاني، مرتبة في خمس قوائم: أجنبي، تركي، آسيوي، أنمي، ومباريات
- **حجب إعلانات عميق وخصوصية** — حماية لخصوصيتك، ومنع المواقع من تتبعك وتحديد موقعك
- **مباريات اليوم وغداً بنتائج مباشرة** — مواعيد ونتائج مباشرة وقنوات، وبث بضغطة زر، وتتحدث من نفسها أول بأول
- **تصغير الفيديو** — كمّل مشاهدتك بزاوية الشاشة وانت تتصفح جوالك
- **المفضلة والتثبيت والإخفاء** — رتّب مواقعك على ذوقك
- **أضف موقعك الخاص** — عندك موقع وما لقيته عندنا؟ من الإعدادات تقدر تضيف أي موقع تبيه، وبيشمله حجب الإعلانات، وبيظهر عندك أنت بس
- **وضع ليلي وحجم خط** — يخلي القوائم داكنه عشان لا تعورك عيونك
- **قائمة مواقع تتحدث من نفسها** — بدون ما تحدّث التطبيق

<div align="center">

<a href="https://www.instagram.com/wu3x/">
  <img src="https://img.shields.io/badge/Instagram-WU3X-0B0B0F?style=for-the-badge&logo=instagram&logoColor=E8C877&labelColor=0B0B0F&color=E8C877" alt="Instagram WU3X" height="40"/>
</a>

</div>

---

## البنية المعمارية

```mermaid
flowchart TD
    subgraph L1["طبقة التوزيع"]
        direction LR
        DL["موقع التحميل<br/>واجهة رسمية واحدة"]
        REL["إصدارات GitHub<br/>آيفون · أندرويد · ويندوز"]
    end
    subgraph L2["طبقة الإعدادات البعيدة"]
        direction LR
        CFG["قائمة المواقع<br/>تحديث دون إصدار جديد"]
        ANN["التنبيهات<br/>رسائل تصل عند فتح التطبيق"]
    end
    subgraph L3["طبقة التطبيق"]
        APP["تطبيق روح<br/>تجربة موحدة على كل منصة"]
    end
    subgraph L4["طبقة الحماية والتشغيل"]
        direction LR
        SHIELD["حجب الإعلانات والتتبع<br/>حماية داخل عارض المواقع"]
        PLAYER["مشغّل IPTV مدمج<br/>تشغيل وتصغير للفيديو"]
    end
    DL -->|"توجيه للتحميل"| REL
    REL -->|"تثبيت وتحديث"| APP
    CFG -->|"مزامنة عند الفتح"| APP
    ANN -->|"مزامنة عند الفتح"| APP
    APP --> SHIELD
    APP --> PLAYER
    classDef gold fill:#0B0B0F,stroke:#E8C877,color:#E8C877,stroke-width:2px
    class DL,REL,CFG,ANN,APP,SHIELD,PLAYER gold
    style L1 fill:#141008,stroke:#8A6D2F,color:#E8C877
    style L2 fill:#141008,stroke:#8A6D2F,color:#E8C877
    style L3 fill:#141008,stroke:#8A6D2F,color:#E8C877
    style L4 fill:#141008,stroke:#8A6D2F,color:#E8C877
    linkStyle default stroke:#E8C877,stroke-width:2px
```

---

## إخلاء المسؤولية

تطبيق «روح» مجرد واجهة عرض وتنقّل، ولا يستضيف أو يخزّن أو يرفع أي محتوى مرئي على خوادمه الخاصة، ولا يملك حقوق الأفلام والمسلسلات المعروضة من خلاله. جميع المواقع التي تظهر داخل التطبيق مواقع خارجية مستقلة تمامًا عن التطبيق وإدارته، وتقع مسؤولية محتواها وسياساتها على أصحاب تلك المواقع وحدهم.

ونؤكد احترامنا الكامل لحقوق الملكية الفكرية وحقوق النشر لأصحاب المحتوى. وفي حال اعتقد أي صاحب حق أن محتوى ما ينتهك حقوقه، فيمكنه التواصل معنا لتقديم طلب مراجعة، وسنقوم بدراسة الطلب واتخاذ الإجراء المناسب في أسرع وقت ممكن.

---

<div align="center">

## 🇬🇧 English

### All movie and series sites, ad-free, with a built-in IPTV player

<img src="https://img.shields.io/badge/Foreign-0B0B0F?style=for-the-badge&labelColor=0B0B0F&color=E8C877" alt="Foreign" height="36"/>
&nbsp;
<img src="https://img.shields.io/badge/Turkish-0B0B0F?style=for-the-badge&labelColor=0B0B0F&color=E8C877" alt="Turkish" height="36"/>
&nbsp;
<img src="https://img.shields.io/badge/Asian-0B0B0F?style=for-the-badge&labelColor=0B0B0F&color=E8C877" alt="Asian" height="36"/>
&nbsp;
<img src="https://img.shields.io/badge/Anime-0B0B0F?style=for-the-badge&labelColor=0B0B0F&color=E8C877" alt="Anime" height="36"/>
&nbsp;
<img src="https://img.shields.io/badge/Matches-0B0B0F?style=for-the-badge&labelColor=0B0B0F&color=E8C877" alt="Matches" height="36"/>

</div>

---

<div align="center">

## ⬇️ Download

<img src="https://img.shields.io/badge/Apple-0B0B0F?style=for-the-badge&logo=apple&logoColor=E8C877" alt="Apple" height="28"/> <img src="https://img.shields.io/badge/Android-0B0B0F?style=for-the-badge&logo=android&logoColor=E8C877" alt="Android" height="28"/> <img src="https://img.shields.io/badge/Windows-0B0B0F?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZmlsbD0iI0U4Qzg3NyIgZD0iTTMgNS41IDEwLjUgNC40djcuMUgzek0xMiA0LjIgMjEgM3Y4LjVoLTl6TTMgMTNoNy41djcuMUwzIDE5ek0xMiAxM2g5djguNWwtOS0xLjJ6Ii8%2BPC9zdmc%2B" alt="Windows" height="28"/>

<br/>

<a href="https://wu3x.github.io/rouh-iptv-releases">
  <img src="https://img.shields.io/badge/DOWNLOAD-E8C877?style=for-the-badge&logo=download&logoColor=0B0B0F&labelColor=E8C877&color=E8C877" alt="DOWNLOAD" width="320" height="52"/>
</a>

</div>

---

<div align="center">

## 🎬 Inside the App

<img src="docs/app-preview.GIF" width="640" alt="ROUH app preview"/>

</div>

---

## App Features

- **66 series and movie sites** — includes series and movie sites without ads and completely free, organised into five menus: Foreign, Turkish, Asian, Anime, and Matches
- **Deep ad blocking and privacy** — protection for your privacy, stopping sites from tracking you and locating you
- **Today's and tomorrow's matches with live scores** — schedules, live scores and channels, with streaming at the tap of a button, updating on their own
- **Picture-in-picture video** — keep watching in the corner of your screen while you browse your phone
- **Favourites, pinning and hiding** — arrange your sites your way
- **Add your own site** — have a site you couldn't find with us? From Settings you can add any site you like, ad blocking will cover it, and it will show for you only
- **Night mode and font size** — keeps the menus dark so they don't hurt your eyes
- **A site list that updates itself** — without updating the app

<div align="center">

<a href="https://www.instagram.com/wu3x/">
  <img src="https://img.shields.io/badge/Instagram-WU3X-0B0B0F?style=for-the-badge&logo=instagram&logoColor=E8C877&labelColor=0B0B0F&color=E8C877" alt="Instagram WU3X" height="40"/>
</a>

</div>

---

## Architecture

```mermaid
flowchart TD
    subgraph L1["Distribution layer"]
        direction LR
        DL["Download site<br/>One official front door"]
        REL["GitHub releases<br/>iPhone · Android · Windows"]
    end
    subgraph L2["Remote configuration layer"]
        direction LR
        CFG["Site list<br/>Updated without a new release"]
        ANN["Announcements<br/>Delivered when the app opens"]
    end
    subgraph L3["Application layer"]
        APP["ROUH app<br/>One experience on every platform"]
    end
    subgraph L4["Protection and playback layer"]
        direction LR
        SHIELD["Ad and tracking blocking<br/>Protection inside the site viewer"]
        PLAYER["Built-in IPTV player<br/>Playback with picture-in-picture"]
    end
    DL -->|"Directs to downloads"| REL
    REL -->|"Install and update"| APP
    CFG -->|"Synced on launch"| APP
    ANN -->|"Synced on launch"| APP
    APP --> SHIELD
    APP --> PLAYER
    classDef gold fill:#0B0B0F,stroke:#E8C877,color:#E8C877,stroke-width:2px
    class DL,REL,CFG,ANN,APP,SHIELD,PLAYER gold
    style L1 fill:#141008,stroke:#8A6D2F,color:#E8C877
    style L2 fill:#141008,stroke:#8A6D2F,color:#E8C877
    style L3 fill:#141008,stroke:#8A6D2F,color:#E8C877
    style L4 fill:#141008,stroke:#8A6D2F,color:#E8C877
    linkStyle default stroke:#E8C877,stroke-width:2px
```

---

## Disclaimer

The "ROUH" app is merely a viewing and navigation interface. It does not host, store or upload any visual content on its own servers, and it does not own the rights to the movies and series shown through it. All sites that appear inside the app are external sites, completely independent of the app and its management, and responsibility for their content and policies lies solely with the owners of those sites.

We affirm our full respect for the intellectual property rights and copyrights of content owners. If any rights holder believes that some content infringes their rights, they may contact us to submit a review request, and we will study the request and take the appropriate action as soon as possible.

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:4A3608,100:0B0B0F&height=110&section=footer&text=%D8%B1%D9%88%D8%AD%D9%8C%20%D8%B5%D9%8F%D9%86%D8%B9%D8%AA%20%D9%84%D8%AA%D9%8F%D8%B4%D8%A7%D9%87%D8%AF&fontSize=30&fontColor=E8C877&fontAlignY=72" width="100%" alt="روحٌ صُنعت لتُشاهد"/>

</div>

# استوديو سحابة نقاط ليدار المسيّرات | Drone LiDAR Point Cloud Studio

**المبرمج مرتضى · Programmer Mortada** — هندسة طائرات مسيّرة | Drone Engineering

🔗 المعاينة الحية | Live preview: https://murtaza-omr.github.io/drone-lidar-pointcloud-studio/

## العربية

مشروع حقيقي بالكامل يحلّل سحابة نقاط ليدار مسيّرة (XYZ/CSV بالمتر، مع `intensity` و`classification` اختيارياً) داخل المتصفح، دون رفع أي ملف إلى خادم. فكرة منتشرة في أمريكا وأوروبا (تقارير جودة ليدار واشتقاق DTM/DSM) ونادرة بالعربي في الشرق الأوسط.

### الميزات الحقيقية
- لوحة تحكم حية بارزة بـ8 مؤشرات محسوبة من بياناتك: عدد النقاط، الكثافة (نقطة/م²)، التباعد، المساحة، مدى الارتفاع، الحجم فوق DTM، نسبة الغطاء فوق العتبة، نسبة الخلايا الفارغة + حكم جودة.
- شبكات DTM/DSM/CHM بحجم خلية قابل للضبط: DTM من نقاط أرض مصنّفة ASPRS 2 عند كفاية التغطية مع ملء الخلايا بلا أرض بأقرب أرض (BFS)، وإلا تقريب «أدنى نقطة بالخلية» معلن بصراحة.
- خريطة نقاط من الأعلى ملوّنة بالارتفاع/الارتفاع فوق DTM/الشدة/التصنيف، مع خط مقطع جانبي.
- مقطع جانبي (Profile) حقيقي بشريحة بعرض خليتين، وهيستوغرام ارتفاعات، وشرائح تصنيف ASPRS أو شرائح ارتفاع فوق DTM.
- دقة نقاط تحقق مساحية: RMSE وMAE والانحياز وأكبر خطأ مقابل DTM.
- استبعاد شواذ الارتفاع بـIQR، وتصدير النقاط النظيفة وشبكة DTM/DSM/CHM بصيغة CSV، وتقرير JSON، وخريطة PNG.
- مساعد صابونة AI 🔴 (كرة حمراء بعينين تتبعان المؤشر) يجيب محلياً عن المشروع وبياناتك الحالية، والأسئلة العامة عبر خادم صابونة — دون أي مفتاح API منك.
- ثنائي اللغة عربي RTL / إنجليزي LTR، تصميم حديث متحرك، يعمل على الهاتف.

### طريقة الاستخدام
1. صدّر سحابة النقاط من برنامج الليدار بصيغة XYZ أو CSV بالمتر (`x,y,z` واختيارياً `intensity,classification`). ملفات LAS/LAZ الثنائية غير مدعومة في المتصفح.
2. الصقها أو ارفع الملف واضغط «حلّل النقاط» — أو جرّب العيّنة المعلَّمة أولاً.
3. اضبط حجم الخلية وعتبة الغطاء وتلوين الخريطة؛ اللوحة والرسوم تتحدث فوراً.
4. حرّك شريحة المقطع الجانبي لفحص مبنى أو شجرة أو كومة مواد.
5. الصق نقاط التحقق `x,y,z_ref` لحساب RMSE، ثم صدّر النتائج.

### حدود صادقة
DTM بتقريب أدنى نقطة ليس تصنيف أرض احترافياً كاملاً؛ الحجم = مجموع (DSM−DTM) × مساحة الخلية؛ العيّنة بيانات تجريبية مولّدة ومعلَّمة، وكل أرقامها محسوبة فعلياً منها. الحد الأقصى 250,000 نقطة.

## English

A fully real project that analyzes a drone LiDAR point cloud (XYZ/CSV in meters, optional `intensity` and `classification`) in the browser, with no file uploaded to any server. Common in the US and Europe (LiDAR QA reports, DTM/DSM derivation), rare in Arabic in the Middle East.

### Real features
- Prominent live dashboard with 8 indicators computed from your data: point count, density (pts/m²), spacing, area, elevation range, volume above DTM, cover above threshold, void-cell % — plus a quality verdict.
- DTM/DSM/CHM grids with adjustable cell size: DTM from classified ASPRS 2 ground when coverage suffices, with nearest-ground (BFS) fill for no-ground cells; otherwise a clearly declared lowest-point-per-cell approximation.
- Top-down point map colored by elevation / height above DTM / intensity / class, with a profile line.
- Real cross-section profile (two-cell slice), elevation histogram, and ASPRS class or height-above-DTM bands.
- Surveyed checkpoint accuracy: RMSE, MAE, bias and max error against the DTM.
- IQR elevation-outlier exclusion; export cleaned points and the DTM/DSM/CHM grid as CSV, a JSON report, and a PNG map.
- Sabouna AI assistant 🔴 (red ball, eyes follow your pointer) answering locally about the project and your current data; general questions go through the Sabouna server — no API key from you, ever.
- Fully bilingual Arabic RTL / English LTR, modern animated design, phone-friendly.

### How to use
1. Export the point cloud from your LiDAR software as XYZ or CSV in meters (`x,y,z`, optional `intensity,classification`). Binary LAS/LAZ is not supported in the browser.
2. Paste or upload it and press “Analyze points” — or try the labeled sample first.
3. Adjust cell size, cover threshold and map coloring; dashboard and charts update instantly.
4. Move the profile slice to inspect a building, tree or stockpile.
5. Paste checkpoints `x,y,z_ref` to compute RMSE, then export results.

### Honest limits
The lowest-point DTM is not full professional ground classification; volume = Σ(DSM−DTM) × cell area; the sample is generated demo data, clearly labeled, with all numbers really computed from it. Limit: 250,000 points.

## التواصل | Contact
- Instagram: [@hd34](https://instagram.com/hd34)
- Phone: [+17633422732](tel:+17633422732) · [+447576061496](tel:+447576061496)
- المنصة | Platform: https://murtaza-omr.github.io/

**المبرمج مرتضى / Programmer Mortada**

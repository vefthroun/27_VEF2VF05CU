# Skipulagning lokaverkefnis

Góður undirbúningur minnkar tvíverknað og hjálpar hópnum að ljúka grunnkröfum áður en farið er í viðbætur. Hópurinn samræmir ákvarðanir sínar og tryggir að allir skilji heildarlausnina, ekki aðeins sinn eigin verkþátt.

## Ákvarðanir áður en forritun hefst

Skrifið stutta verkefnalýsingu sem svarar eftirfarandi:

1. Hvaða áhugamáli tengist vefurinn og hverjir eru ætlaðir notendur?
2. Hvaða API verður notað og hvaða gögn sækir vefurinn?
3. Hvaða síður þurfa að vera til og hvaða aðgerðir getur notandi framkvæmt?
4. Hvaða gögn verða geymd í TinyDB og hvernig tengjast þau notendum?
5. Hvernig verður aðgangi að notenda- og stjórnandasíðum stýrt?

Teiknið einfalt efnisyfirlit eða flæðirit áður en sniðmát og leiðir eru útfærð. Ein möguleg uppbygging er forsíða/blogg, síða með API-gögnum og leit, prófílsíða notanda með færslum og stjórnborð fyrir stjórnanda.

## Verkaskipting í 2–3 manna hópi

Skiptið stærri verkþáttum niður í verkefni sem hægt er að ljúka og prófa á einum eða tveimur vinnutímum. Hlutverk geta til dæmis verið:

- API og gagnasöfnun: velja API, prófa fyrirspurnir og vinna með svör.
- Flask og gagnagrunnur: leiðir, innskráning og TinyDB-aðgerðir.
- Viðmót og efni: sniðmát, framsetning, texti og myndir.

Þetta eru ekki föst hlutverk. Látið hlutverk skarast og skiptið þeim til, svo allir kynnist API, bakenda, sniðmátum og gagnavinnslu. Yfirfarið kóða hvers annars og ræðið breytingar áður en þær eru sameinaðar.

## Vinnuferli

- Haldið verkefnalista með ábyrgðaraðila og stöðu: óhafið, í vinnslu eða lokið.
- Notið Git til að vista litlar, afmarkaðar breytingar og sameina þær reglulega.
- Prófið breytingu áður en hún er merkt lokið; prófið sérstaklega innskráningu, hlutverk, CRUD-aðgerðir og API-villur.
- Geymið lykla og leynigildi í umhverfisbreytum, ekki í kóða eða útgáfustýringu.
- Haldið sameiginlegum `README` eða keyrsluleiðbeiningum uppfærðum svo allir geti sett verkefnið upp.
- Hafið reglulega stutta yfirferð þar sem allir sýna framvindu og segja frá hindrunum.

## Skipulag Flask-forritsins

Hafið slóðir, sniðmát, kyrrstæðar skrár og gagnavinnslu í skýrum einingum. Til dæmis má nota Flask Blueprints fyrir aðskilin svæði eins og blogg og API. Geymið gagnagrunnsskrár í afmarkaðri gagnamöppu og setjið ekki tímabundnar skrár eða sýndarumhverfi í skilapakkann.

`Forrit_skipulagning.md` sýnir dæmi um tæknilegt skipulag Flask-forrits. Það er viðmið til að laga að verkefninu, ekki skyldubundin mappaskipan.

## Samvinna og kynning

Áður en skilum lýkur skal hópurinn fara sameiginlega yfir helstu skrár og keyra verkefnið á hreinni uppsetningu ef hægt er. Við kynningu á hver nemandi að geta lýst markmiði vefsins, gagnaleið frá API að síðu, gagnageymslu, aðgangsstýringu og eigin framlagi.

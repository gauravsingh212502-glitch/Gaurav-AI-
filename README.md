GauravAI आप सभी का स्वागत है 
जय श्री महाकाल ॐ 🙏 🚩 

<html lang="hi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#102b55">
<title>Gaurav AI GK GS Quiz</title>
<style>
:root{--navy:#102b55;--blue:#2463eb;--bg:#f3f6fc;--ink:#17243b;--muted:#66748a;--green:#16834a;--red:#c63838}
*{box-sizing:border-box}body{margin:0;background:var(--bg);font-family:system-ui,-apple-system,"Noto Sans Devanagari",sans-serif;color:var(--ink)}
header{background:linear-gradient(125deg,#102b55,#2459a8);color:white;padding:26px 16px 34px;text-align:center}
header h1{margin:0;font-size:clamp(25px,5vw,38px)}header p{margin:8px 0 0;color:#dce8ff}
main{width:min(920px,94%);margin:-18px auto 35px}
.panel{background:white;border-radius:18px;padding:20px;box-shadow:0 8px 28px #1c376515;margin-bottom:16px}
h2{margin:0 0 14px;font-size:21px}.muted{color:var(--muted);font-size:14px}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(135px,1fr));gap:10px}
button,select{font:inherit}button{border:0;border-radius:11px;padding:12px 16px;cursor:pointer;font-weight:650}
.primary{background:var(--blue);color:white}.secondary{background:#eaf0ff;color:#1748a5}.category{background:#f3f6fc;color:#24344f;border:1px solid #e0e7f2;text-align:left}.category.active{background:#e7efff;border:2px solid var(--blue);color:#1748a5}
input,select{width:100%;padding:12px;border:1px solid #d7dfeb;border-radius:10px;background:white;color:var(--ink)}
.row{display:flex;gap:10px;align-items:center;flex-wrap:wrap}.row>*{flex:1}
.stats{display:grid;grid-template-columns:repeat(3,1fr);gap:9px;margin:14px 0}.stat{background:#f5f8ff;border-radius:12px;padding:12px;text-align:center}.stat b{display:block;font-size:22px;color:var(--navy)}
#quiz,#result{display:none}.topline{display:flex;justify-content:space-between;gap:12px;color:var(--muted);font-size:14px;margin-bottom:12px}
.bar{height:8px;background:#e8edf5;border-radius:20px;overflow:hidden;margin-bottom:18px}.bar span{display:block;height:100%;background:var(--blue);width:0;transition:.2s}
.question{font-size:20px;font-weight:700;line-height:1.55;margin:12px 0 18px}
.option{display:block;width:100%;text-align:left;background:#f7f9fd;border:1.5px solid #dce4f0;margin:9px 0;color:var(--ink);font-weight:550}
.option:disabled{cursor:default;opacity:1}.option.correct{border-color:var(--green);background:#eaf8f0;color:#11663a}.option.wrong{border-color:var(--red);background:#fff0f0;color:#a32626}
.feedback{display:none;padding:12px;border-radius:10px;background:#f1f5fb;margin-top:12px;line-height:1.5}
.actions{display:flex;gap:10px;margin-top:18px}.actions button{flex:1}
.result-score{font-size:44px;font-weight:800;color:var(--blue);text-align:center}
.review-item{padding:12px 0;border-bottom:1px solid #e8edf5}.review-item:last-child{border:0}
footer{text-align:center;color:var(--muted);font-size:13px;padding:12px}
@media(max-width:520px){.panel{padding:16px}.question{font-size:18px}.actions{flex-direction:column}.stats{gap:6px}.stat{padding:9px}}
</style>
</head>
<body>
<header>
  <h1>📚 Gaurav AI GK GS Quiz</h1>
  <p>रोज़ अभ्यास करो • अपना स्कोर बढ़ाओ • सफलता की ओर बढ़ो</p>
</header>
<main>
<section id="home" class="panel">
  <h2>अपना क्विज़ चुनें</h2>
  <p class="muted">विषय चुनें और प्रश्नों की संख्या तय करके अभ्यास शुरू करें।</p>
  <div id="categories" class="grid"></div>
  <div class="row" style="margin-top:16px">
    <div><label for="count" class="muted">प्रश्नों की संख्या</label><select id="count"><option>10</option><option>20</option><option>25</option><option>30</option><option>50</option></select></div>
    <div><label for="mode" class="muted">प्रश्न क्रम</label><select id="mode"><option value="shuffle">रैंडम</option><option value="normal">सामान्य</option></select></div>
  </div>
  <div class="stats">
    <div class="stat"><b id="totalQ">3000+ </b><span class="muted">कुल उपलब्ध प्रश्न</span></div>
    <div class="stat"><b>8</b><span class="muted">विषय</span></div>
    <div class="stat"><b>4</b><span class="muted">विकल्प प्रति प्रश्न</span></div>
  </div>
  <button class="primary" style="width:100%" onclick="startQuiz()">क्विज़ शुरू करें 🚀</button>
  <p class="muted" style="margin-bottom:0;margin-top:12px">नोट: इस शुरुआती संस्करण में 3000+ मौलिक अभ्यास प्रश्न हैं। नीचे दिए गए QUESTIONS बैंक में इसी फॉर्मेट से प्रश्न जोड़कर इसे 1000+ तक बढ़ाया जा सकता है।</p>
</section>

<section id="quiz" class="panel">
  <div class="topline"><span id="progressText">प्रश्न 1/10</span><span id="scoreText">स्कोर: 0</span></div>
  <div class="bar"><span id="progressBar"></span></div>
  <div class="muted" id="subjectLabel"></div>
  <div class="question" id="questionText"></div>
  <div id="options"></div>
  <div id="feedback" class="feedback"></div>
  <div class="actions"><button class="secondary" onclick="quitQuiz()">क्विज़ छोड़ें</button><button id="nextBtn" class="primary" onclick="nextQuestion()" disabled>अगला प्रश्न →</button></div>
</section>

<section id="result" class="panel">
  <h2 style="text-align:center">क्विज़ पूरा हुआ! 🎉</h2>
  <div class="result-score" id="finalScore">0/10</div>
  <p id="resultMessage" style="text-align:center"></p>
  <div class="stats">
    <div class="stat"><b id="correctCount">0</b><span class="muted">सही</span></div>
    <div class="stat"><b id="wrongCount">0</b><span class="muted">गलत</span></div>
    <div class="stat"><b id="percent">0%</b><span class="muted">प्रतिशत</span></div>
  </div>
  <h2>उत्तर की समीक्षा</h2>
  <div id="review"></div>
  <button class="primary" style="width:100%;margin-top:16px" onclick="goHome()">फिर से अभ्यास करें</button>
</section>
<footer>© <span id="year"></span> Gaurav AI GK GS Quiz • अभ्यास ही सफलता की कुंजी है</footer>
</main>
<script>
// नया प्रश्न जोड़ने का फॉर्मेट:
// {category:"इतिहास", q:"प्रश्न?", options:["विकल्प A","विकल्प B","विकल्प C","विकल्प D"], answer:0, explanation:"सही उत्तर का छोटा कारण।"}

const QUESTIONS = [
{category:"इतिहास",q:"भारत का प्रथम स्वतंत्रता संग्राम किस वर्ष हुआ?",options:["1757","1857","1885","1942"],answer:1,explanation:"1857 में व्यापक विद्रोह हुआ, जिसे प्रथम स्वतंत्रता संग्राम कहा जाता है।"},
{category:"इतिहास",q:"भारतीय राष्ट्रीय कांग्रेस की स्थापना किस वर्ष हुई?",options:["1885","1905","1919","1920"],answer:0,explanation:"भारतीय राष्ट्रीय कांग्रेस की स्थापना 1885 में हुई थी।"},
{category:"इतिहास",q:"सम्राट अशोक किस वंश से संबंधित थे?",options:["गुप्त","मौर्य","कुषाण","चोल"],answer:1,explanation:"अशोक मौर्य वंश के प्रमुख सम्राट थे।"},
{category:"इतिहास",q:"दांडी मार्च किस आंदोलन से संबंधित था?",options:["भारत छोड़ो","असहयोग","नमक सत्याग्रह","स्वदेशी"],answer:2,explanation:"1930 का दांडी मार्च नमक कानून के विरोध में नमक सत्याग्रह का हिस्सा था।"},
{category:"इतिहास",q:"‘गीतांजलि’ के लेखक कौन हैं?",options:["बंकिमचंद्र चट्टोपाध्याय","रवीन्द्रनाथ टैगोर","मुंशी प्रेमचंद","सरोजिनी नायडू"],answer:1,explanation:"‘गीतांजलि’ रवीन्द्रनाथ टैगोर की प्रसिद्ध कृति है।"},
{category:"भूगोल",q:"भारत की सबसे लंबी नदी कौन-सी है जो पूरी तरह भारत में बहती है?",options:["गंगा","गोदावरी","ब्रह्मपुत्र","नर्मदा"],answer:1,explanation:"गोदावरी भारत में पूरी तरह बहने वाली सबसे लंबी नदी है।"},
{category:"भूगोल",q:"भारत का मानक समय किस देशांतर पर आधारित है?",options:["68°7′ पूर्व","75° पूर्व","82°30′ पूर्व","90° पूर्व"],answer:2,explanation:"भारत का मानक समय 82°30′ पूर्व देशांतर पर आधारित है।"},
{category:"भूगोल",q:"काजीरंगा राष्ट्रीय उद्यान किस राज्य में है?",options:["असम","गुजरात","राजस्थान","केरल"],answer:0,explanation:"काजीरंगा राष्ट्रीय उद्यान असम में स्थित है।"},
{category:"भूगोल",q:"भारत में सबसे अधिक वर्षा वाला स्थान मौसिनराम किस राज्य में है?",options:["मेघालय","सिक्किम","असम","त्रिपुरा"],answer:0,explanation:"मौसिनराम मेघालय के पूर्वी खासी हिल्स क्षेत्र में है।"},
{category:"भूगोल",q:"थार मरुस्थल मुख्यतः किस राज्य में स्थित है?",options:["मध्य प्रदेश","राजस्थान","हरियाणा","पंजाब"],answer:1,explanation:"थार मरुस्थल का अधिकांश भाग राजस्थान में है।"},
{category:"संविधान",q:"भारतीय संविधान कब लागू हुआ?",options:["15 अगस्त 1947","26 नवंबर 1949","26 जनवरी 1950","2 अक्टूबर 1950"],answer:2,explanation:"भारतीय संविधान 26 जनवरी 1950 को लागू हुआ।"},
{category:"संविधान",q:"संविधान सभा की प्रारूप समिति के अध्यक्ष कौन थे?",options:["डॉ. राजेंद्र प्रसाद","डॉ. बी.आर. आंबेडकर","जवाहरलाल नेहरू","सरदार पटेल"],answer:1,explanation:"प्रारूप समिति के अध्यक्ष डॉ. भीमराव आंबेडकर थे।"},
{category:"संविधान",q:"मौलिक अधिकार संविधान के किस भाग में हैं?",options:["भाग I","भाग II","भाग III","भाग IV"],answer:2,explanation:"मौलिक अधिकार संविधान के भाग III में दिए गए हैं।"},
{category:"संविधान",q:"भारत में राष्ट्रपति का कार्यकाल कितने वर्ष का होता है?",options:["4 वर्ष","5 वर्ष","6 वर्ष","7 वर्ष"],answer:1,explanation:"राष्ट्रपति का सामान्य कार्यकाल पाँच वर्ष होता है।"},
{category:"संविधान",q:"लोकसभा का सामान्य कार्यकाल कितना होता है?",options:["4 वर्ष","5 वर्ष","6 वर्ष","स्थायी"],answer:1,explanation:"लोकसभा का सामान्य कार्यकाल पाँच वर्ष है, जब तक पहले भंग न हो।"},
{category:"विज्ञान",q:"मानव शरीर में रक्त को छानने का मुख्य कार्य कौन करता है?",options:["हृदय","फेफड़े","गुर्दे","आमाशय"],answer:2,explanation:"गुर्दे रक्त से अपशिष्ट पदार्थ छानकर मूत्र बनाते हैं।"},

{
category:"संविधान",
q:"भारत में राष्ट्रपति शासन किस अनुच्छेद के अंतर्गत लगाया जाता है?",
options:["अनुच्छेद 352","अनुच्छेद 356","अनुच्छेद 360","अनुच्छेद 368"],
answer:1,
explanation:"अनुच्छेद 356 के अंतर्गत राज्य में संवैधानिक तंत्र विफल होने पर राष्ट्रपति शासन लगाया जा सकता है।"
},
{
category:"संविधान",
q:"वित्तीय आपातकाल किस अनुच्छेद में है?",
options:["अनुच्छेद 352","अनुच्छेद 356","अनुच्छेद 360","अनुच्छेद 370"],
answer:2,
explanation:"अनुच्छेद 360 वित्तीय आपातकाल से संबंधित है।"
},
{
category:"संविधान",
q:"भारतीय संविधान में कुल कितनी अनुसूचियाँ हैं?",
options:["10","11","12","14"],
answer:2,
explanation:"भारतीय संविधान में वर्तमान में 12 अनुसूचियाँ हैं।"
},
{
category:"संविधान",
q:"भारत के मुख्य न्यायाधीश की नियुक्ति कौन करता है?",
options:["प्रधानमंत्री","राष्ट्रपति","लोकसभा अध्यक्ष","राज्यपाल"],
answer:1,
explanation:"भारत के राष्ट्रपति मुख्य न्यायाधीश की नियुक्ति करते हैं।"
},
{
category:"संविधान",
q:"भारतीय संविधान का अनुच्छेद 14 किससे संबंधित है?",
options:["समानता का अधिकार","शिक्षा का अधिकार","धार्मिक स्वतंत्रता","शोषण के विरुद्ध अधिकार"],
answer:0,
explanation:"अनुच्छेद 14 कानून के समक्ष समानता और कानूनों के समान संरक्षण की गारंटी देता है।"
},
{
category:"संविधान",
q:"भारत का राष्ट्रीय आपातकाल किस अनुच्छेद में है?",
options:["अनुच्छेद 352","अनुच्छेद 356","अनुच्छेद 360","अनुच्छेद 324"],
answer:0,
explanation:"अनुच्छेद 352 राष्ट्रीय आपातकाल से संबंधित है।"
},
{
category:"संविधान",
q:"भारतीय संविधान में संशोधन की प्रक्रिया किस अनुच्छेद में है?",
options:["अनुच्छेद 324","अनुच्छेद 368","अनुच्छेद 370","अनुच्छेद 280"],
answer:1,
explanation:"अनुच्छेद 368 संविधान संशोधन की प्रक्रिया बताता है।"
},
{
category:"संविधान",
q:"भारत के उपराष्ट्रपति का चुनाव कौन करता है?",
options:["केवल लोकसभा","केवल राज्यसभा","संसद के दोनों सदनों के सदस्य","जनता"],
answer:2,
explanation:"उपराष्ट्रपति का चुनाव संसद के दोनों सदनों के सदस्य करते हैं।"
},
{
category:"संविधान",
q:"लोकसभा की कार्यवाही का संचालन कौन करता है?",
options:["राष्ट्रपति","प्रधानमंत्री","लोकसभा अध्यक्ष","उपराष्ट्रपति"],
answer:2,
explanation:"लोकसभा अध्यक्ष सदन की कार्यवाही का संचालन करते हैं।"
},
{
category:"संविधान",
q:"भारतीय संविधान में संघीय व्यवस्था की प्रेरणा मुख्यतः किस देश से ली गई है?",
options:["ब्रिटेन","कनाडा","अमेरिका","जापान"],
answer:1,
explanation:"भारतीय संविधान की संघीय व्यवस्था के कई प्रावधान कनाडा से प्रेरित हैं।"
},
{
category:"विज्ञान",
q:"मानव शरीर की सबसे बड़ी ग्रंथि कौन सी है?",
options:["अग्न्याशय","यकृत","थायरॉइड","पीयूष ग्रंथि"],
answer:1,
explanation:"यकृत मानव शरीर की सबसे बड़ी ग्रंथि है।"
},
{
category:"विज्ञान",
q:"मानव शरीर की सबसे बड़ी हड्डी कौन सी है?",
options:["टिबिया","फीमर","रेडियस","ह्यूमरस"],
answer:1,
explanation:"फीमर जांघ की हड्डी है और शरीर की सबसे बड़ी हड्डी है।"
},
{
category:"विज्ञान",
q:"मानव शरीर में रक्त का लाल रंग किसके कारण होता है?",
options:["प्लाज्मा","हीमोग्लोबिन","प्लेटलेट्स","इंसुलिन"],
answer:1,
explanation:"हीमोग्लोबिन में उपस्थित लौह तत्व रक्त को लाल रंग देता है।"
},
{
category:"विज्ञान",
q:"मानव शरीर का सामान्य तापमान कितना होता है?",
options:["35°C","37°C","39°C","40°C"],
answer:1,
explanation:"मानव शरीर का औसत सामान्य तापमान लगभग 37°C होता है।"
},
{
category:"विज्ञान",
q:"मानव हृदय में कितने कक्ष होते हैं?",
options:["2","3","4","5"],
answer:2,
explanation:"मानव हृदय में दो आलिंद और दो निलय होते हैं।"
},
{
category:"विज्ञान",
q:"रक्त का थक्का जमाने में कौन सा विटामिन सहायक है?",
options:["विटामिन A","विटामिन B","विटामिन C","विटामिन K"],
answer:3,
explanation:"विटामिन K रक्त के थक्के बनने की प्रक्रिया में सहायक है।"
},
{
category:"विज्ञान",
q:"पौधे अपना भोजन किस प्रक्रिया से बनाते हैं?",
options:["श्वसन","प्रकाश संश्लेषण","वाष्पोत्सर्जन","पाचन"],
answer:1,
explanation:"हरे पौधे सूर्य के प्रकाश की सहायता से प्रकाश संश्लेषण द्वारा भोजन बनाते हैं।"
},
{
category:"विज्ञान",
q:"प्रकाश संश्लेषण में कौन सी गैस उपयोग होती है?",
options:["ऑक्सीजन","नाइट्रोजन","कार्बन डाइऑक्साइड","हाइड्रोजन"],
answer:2,
explanation:"पौधे प्रकाश संश्लेषण में कार्बन डाइऑक्साइड का उपयोग करते हैं।"
},
{
category:"विज्ञान",
q:"जल का रासायनिक सूत्र क्या है?",
options:["CO2","H2O","O2","NaCl"],
answer:1,
explanation:"जल के एक अणु में दो हाइड्रोजन और एक ऑक्सीजन परमाणु होता है।"
},
{
category:"विज्ञान",
q:"सामान्य नमक का रासायनिक नाम क्या है?",
options:["सोडियम क्लोराइड","कैल्शियम कार्बोनेट","पोटैशियम नाइट्रेट","सोडियम बाइकार्बोनेट"],
answer:0,
explanation:"सामान्य नमक का रासायनिक सूत्र NaCl है।"
},
{
category:"विज्ञान",
q:"मानव शरीर में सबसे छोटी हड्डी कहाँ पाई जाती है?",
options:["नाक","कान","हाथ","पैर"],
answer:1,
explanation:"स्टेपीज नामक सबसे छोटी हड्डी मध्य कान में होती है।"
},
{
category:"विज्ञान",
q:"ध्वनि की गति सबसे अधिक किसमें होती है?",
options:["गैस","द्रव","ठोस","निर्वात"],
answer:2,
explanation:"सामान्यतः ध्वनि की गति ठोस पदार्थों में सबसे अधिक होती है।"
},
{
category:"विज्ञान",
q:"विद्युत धारा की SI इकाई क्या है?",
options:["वोल्ट","एम्पियर","ओम","वाट"],
answer:1,
explanation:"विद्युत धारा की SI इकाई एम्पियर है।"
},
{
category:"विज्ञान",
q:"बल की SI इकाई क्या है?",
options:["जूल","न्यूटन","वाट","पास्कल"],
answer:1,
explanation:"बल की SI इकाई न्यूटन है।"
},
{
category:"विज्ञान",
q:"पृथ्वी पर गुरुत्वीय त्वरण का औसत मान कितना है?",
options:["4.8 m/s²","6.8 m/s²","9.8 m/s²","12.8 m/s²"],
answer:2,
explanation:"पृथ्वी की सतह पर गुरुत्वीय त्वरण लगभग 9.8 m/s² होता है।"
},
{
category:"विज्ञान",
q:"सूर्य में ऊर्जा किस प्रक्रिया से उत्पन्न होती है?",
options:["दहन","नाभिकीय संलयन","नाभिकीय विखंडन","वाष्पीकरण"],
answer:1,
explanation:"सूर्य में हाइड्रोजन नाभिकों के संलयन से ऊर्जा उत्पन्न होती है।"
},
{
category:"विज्ञान",
q:"मानव शरीर में इंसुलिन हार्मोन कहाँ बनता है?",
options:["यकृत","अग्न्याशय","गुर्दा","हृदय"],
answer:1,
explanation:"अग्न्याशय की बीटा कोशिकाएँ इंसुलिन हार्मोन बनाती हैं।"
},
{
category:"विज्ञान",
q:"विटामिन C की कमी से कौन सा रोग होता है?",
options:["रिकेट्स","स्कर्वी","बेरी-बेरी","रतौंधी"],
answer:1,
explanation:"विटामिन C की कमी से स्कर्वी रोग होता है।"
},
{
{category:"इतिहास",q:"1857 की क्रांति कहाँ से शुरू हुई?",options:["दिल्ली","मेरठ","कानपुर","लखनऊ"],answer:1,explanation:"1857 की क्रांति मेरठ से शुरू हुई।"},
{category:"इतिहास",q:"कांग्रेस की स्थापना कब हुई?",options:["1885","1905","1919","1942"],answer:0,explanation:"कांग्रेस की स्थापना 1885 में हुई।"},
{category:"इतिहास",q:"भारत छोड़ो आंदोलन कब हुआ?",options:["1920","1930","1942","1947"],answer:2,explanation:"भारत छोड़ो आंदोलन 1942 में हुआ।"},
{category:"इतिहास",q:"जलियांवाला बाग हत्याकांड कब हुआ?",options:["1915","1919","1922","1930"],answer:1,explanation:"यह घटना 13 अप्रैल 1919 को हुई।"},
{category:"इतिहास",q:"झाँसी की रानी कौन थीं?",options:["लक्ष्मीबाई","दुर्गावती","अहिल्याबाई","पद्मिनी"],answer:0,explanation:"झाँसी की रानी का नाम लक्ष्मीबाई था।"},
{category:"भूगोल",q:"भारत का सबसे बड़ा राज्य कौन है?",options:["उत्तर प्रदेश","राजस्थान","मध्य प्रदेश","महाराष्ट्र"],answer:1,explanation:"क्षेत्रफल के अनुसार राजस्थान सबसे बड़ा राज्य है।"},
{category:"भूगोल",q:"भारत का सबसे छोटा राज्य कौन है?",options:["गोवा","सिक्किम","त्रिपुरा","मणिपुर"],answer:0,explanation:"क्षेत्रफल के अनुसार गोवा सबसे छोटा राज्य है।"},
{category:"भूगोल",q:"गंगा नदी का उद्गम कहाँ से होता है?",options:["यमुनोत्री","गंगोत्री हिमनद","सियाचिन","मानसरोवर"],answer:1,explanation:"गंगा नदी का उद्गम गंगोत्री हिमनद के गोमुख से भागीरथी के रूप में होता है।"},
{category:"भूगोल",q:"भारत का दक्षिणतम बिंदु कौन सा है?",options:["कन्याकुमारी","इंदिरा पॉइंट","रामेश्वरम","कोच्चि"],answer:1,explanation:"भारत का दक्षिणतम बिंदु इंदिरा पॉइंट है।"},
{category:"भूगोल",q:"थार मरुस्थल किस राज्य में है?",options:["गुजरात","राजस्थान","पंजाब","बिहार"],answer:1,explanation:"थार मरुस्थल का अधिकांश भाग राजस्थान में है।"},
{category:"विज्ञान",q:"मानव शरीर में कितनी हड्डियाँ होती हैं?",options:["206","208","210","212"],answer:0,explanation:"वयस्क मानव शरीर में सामान्यतः 206 हड्डियाँ होती हैं।"},
{category:"विज्ञान",q:"रक्त का लाल रंग किसके कारण होता है?",options:["प्लाज्मा","हीमोग्लोबिन","कैल्शियम","पानी"],answer:1,explanation:"हीमोग्लोबिन रक्त को लाल रंग देता है।"},
{category:"विज्ञान",q:"विटामिन C की कमी से कौन सा रोग होता है?",options:["रिकेट्स","स्कर्वी","रतौंधी","बेरी-बेरी"],answer:1,explanation:"विटामिन C की कमी से स्कर्वी होता है।"},
{category:"विज्ञान",q:"जल का रासायनिक सूत्र क्या है?",options:["CO2","H2O","O2","NaCl"],answer:1,explanation:"जल का सूत्र H2O है।"},
{category:"विज्ञान",q:"मानव शरीर की सबसे बड़ी ग्रंथि कौन सी है?",options:["थायरॉइड","यकृत","अग्न्याशय","पीयूष"],answer:1,explanation:"यकृत शरीर की सबसे बड़ी ग्रंथि है।"},
{category:"राजव्यवस्था",q:"भारतीय संविधान कब लागू हुआ?",options:["1947","1949","1950","1952"],answer:2,explanation:"संविधान 26 जनवरी 1950 को लागू हुआ।"},
{category:"राजव्यवस्था",q:"संविधान प्रारूप समिति के अध्यक्ष कौन थे?",options:["नेहरू","आंबेडकर","पटेल","गांधी"],answer:1,explanation:"डॉ. भीमराव आंबेडकर प्रारूप समिति के अध्यक्ष थे।"},
{category:"राजव्यवस्था",q:"भारत में मतदान की आयु कितनी है?",options:["16 वर्ष","18 वर्ष","21 वर्ष","25 वर्ष"],answer:1,explanation:"मतदान की न्यूनतम आयु 18 वर्ष है।"},
{category:"राजव्यवस्था",q:"लोकसभा का सामान्य कार्यकाल कितना है?",options:["4 वर्ष","5 वर्ष","6 वर्ष","7 वर्ष"],answer:1,explanation:"लोकसभा का सामान्य कार्यकाल 5 वर्ष है।"},
{category:"राजव्यवस्था",q:"भारत का सर्वोच्च न्यायालय कहाँ है?",options:["मुंबई","नई दिल्ली","कोलकाता","चेन्नई"],answer:1,explanation:"सर्वोच्च न्यायालय नई दिल्ली में स्थित है।"}
category:"विज्ञान",
q:"विटामिन D की कमी से बच्चों में कौन सा रोग होता है?",
options:["स्कर्वी","रिकेट्स","एनीमिया","घेंघा"],
answer:1,
explanation:"विटामिन D की कमी से बच्चों में रिकेट्स रोग हो सकता है।"
},
{
category:"विज्ञान",
q:"मानव शरीर में रक्त को छानने का कार्य कौन करता है?",
options:["फेफड़े","गुर्दे","हृदय","आमाशय"],
answer:1,
explanation:"गुर्दे रक्त को छानकर अपशिष्ट पदार्थों को मूत्र के रूप में बाहर निकालते हैं।"
},
{
category:"सामान्य ज्ञान",
q:"भारत का राष्ट्रीय पशु कौन सा है?",
options:["शेर","बाघ","हाथी","तेंदुआ"],
answer:1,
explanation:"बाघ भारत का राष्ट्रीय पशु है।"
},
{
category:"सामान्य ज्ञान",
q:"भारत का राष्ट्रीय पक्षी कौन सा है?",
options:["तोता","मोर","हंस","कबूतर"],
answer:1,
explanation:"मोर भारत का राष्ट्रीय पक्षी है।"
},
{
category:"सामान्य ज्ञान",
q:"भारत का राष्ट्रीय फूल कौन सा है?",
options:["गुलाब","कमल","चमेली","गेंदा"],
answer:1,
explanation:"कमल भारत का राष्ट्रीय फूल है।"
},
{
category:"सामान्य ज्ञान",
q:"भारत का राष्ट्रीय जलीय जीव कौन सा है?",
options:["मगरमच्छ","गंगा डॉल्फिन","कछुआ","शार्क"],
answer:1,
explanation:"गंगा नदी डॉल्फिन भारत का राष्ट्रीय जलीय जीव है।"
},
{
category:"सामान्य ज्ञान",
q:"भारत का राष्ट्रीय गान किसने लिखा था?",
options:["बंकिमचंद्र चट्टोपाध्याय","रवींद्रनाथ टैगोर","महात्मा गांधी","सरोजिनी नायडू"],
answer:1,
explanation:"जन गण मन की रचना रवींद्रनाथ टैगोर ने की थी।"
},
{
category:"सामान्य ज्ञान",
q:"भारत का राष्ट्रीय गीत कौन सा है?",
options:["जन गण मन","वंदे मातरम्","सारे जहाँ से अच्छा","ऐ मेरे वतन के लोगों"],
answer:1,
explanation:"वंदे मातरम् भारत का राष्ट्रीय गीत है।"
},
{
category:"सामान्य ज्ञान",
q:"भारत का राष्ट्रीय कैलेंडर किस संवत पर आधारित है?",
options:["विक्रम संवत","शक संवत","हिजरी संवत","गुप्त संवत"],
answer:1,
explanation:"भारत का राष्ट्रीय कैलेंडर शक संवत पर आधारित है।"
},
{
category:"सामान्य ज्ञान",
q:"भारत में शिक्षक दिवस कब मनाया जाता है?",
options:["5 सितंबर","14 नवंबर","2 अक्टूबर","15 अगस्त"],
answer:0,
explanation:"डॉ. सर्वपल्ली राधाकृष्णन के जन्मदिन 5 सितंबर को शिक्षक दिवस मनाया जाता है।"
},
{
category:"सामान्य ज्ञान",
q:"भारत में बाल दिवस कब मनाया जाता है?",
options:["5 सितंबर","14 नवंबर","26 जनवरी","14 अगस्त"],
answer:1,
explanation:"पंडित जवाहरलाल नेहरू के जन्मदिन 14 नवंबर को बाल दिवस मनाया जाता है।"
},
{
category:"सामान्य ज्ञान",
q:"भारत का सर्वोच्च नागरिक सम्मान कौन सा है?",
options:["पद्मश्री","पद्म भूषण","भारत रत्न","पद्म विभूषण"],
answer:2,
explanation:"भारत रत्न देश का सर्वोच्च नागरिक सम्मान है।"
}

{category:"विज्ञान",q:"पानी का रासायनिक सूत्र क्या है?",options:["CO₂","H₂O","O₂","NaCl"],answer:1,explanation:"पानी के एक अणु में दो हाइड्रोजन और एक ऑक्सीजन परमाणु होता है।"},
{category:"विज्ञान",q:"प्रकाश संश्लेषण में पौधे मुख्यतः कौन-सी गैस ग्रहण करते हैं?",options:["ऑक्सीजन","नाइट्रोजन","कार्बन डाइऑक्साइड","हाइड्रोजन"],answer:2,explanation:"प्रकाश संश्लेषण के दौरान पौधे कार्बन डाइऑक्साइड ग्रहण करते हैं।"},
{category:"विज्ञान",q:"विटामिन C की कमी से कौन-सा रोग होता है?",options:["रिकेट्स","स्कर्वी","बेरी-बेरी","रतौंधी"],answer:1,explanation:"विटामिन C की कमी से स्कर्वी रोग होता है।"},
{category:"विज्ञान",q:"बल की SI इकाई क्या है?",options:["जूल","वाट","न्यूटन","पास्कल"],answer:2,explanation:"बल की SI इकाई न्यूटन है।"},
{category:"खेल",q:"ओलंपिक ध्वज में कितने छल्ले होते हैं?",options:["चार","पाँच","छह","सात"],answer:1,explanation:"ओलंपिक ध्वज पर पाँच जुड़े हुए छल्ले होते हैं।"},
{category:"खेल",q:"क्रिकेट में एक ओवर में कितनी वैध गेंदें होती हैं?",options:["5","6","8","10"],answer:1,explanation:"मानक क्रिकेट में एक ओवर में छह वैध गेंदें होती हैं।"},
{category:"खेल",q:"फीफा विश्व कप किस खेल से संबंधित है?",options:["हॉकी","क्रिकेट","फुटबॉल","टेनिस"],answer:2,explanation:"फीफा विश्व कप फुटबॉल की अंतरराष्ट्रीय प्रतियोगिता है।"},
{category:"कंप्यूटर",q:"CPU का पूरा नाम क्या है?",options:["Central Processing Unit","Computer Personal Unit","Central Program Utility","Control Processing User"],answer:0,explanation:"CPU का पूरा नाम Central Processing Unit है।"},
{category:"कंप्यूटर",q:"कंप्यूटर में डेटा की सबसे छोटी इकाई क्या है?",options:["बाइट","बिट","किलोबाइट","मेगाबाइट"],answer:1,explanation:"बिट कंप्यूटर डेटा की सबसे छोटी इकाई है।"},
{category:"कंप्यूटर",q:"WWW का पूरा नाम क्या है?",options:["World Wide Web","World Web Window","Wide World Work","Web World Wide"],answer:0,explanation:"WWW का अर्थ World Wide Web है।"},
{category:"अर्थव्यवस्था",q:"भारतीय रिजर्व बैंक की स्थापना किस वर्ष हुई?",options:["1935","1947","1949","1950"],answer:0,explanation:"भारतीय रिजर्व बैंक ने 1 अप्रैल 1935 को कार्य शुरू किया।"},
{category:"अर्थव्यवस्था",q:"भारत में GST कब लागू हुआ?",options:["1 जनवरी 2016","1 जुलाई 2017","1 अप्रैल 2018","15 अगस्त 2017"],answer:1,explanation:"भारत में वस्तु एवं सेवा कर 1 जुलाई 2017 से लागू हुआ।"},
{category:"सामान्य ज्ञान",q:"भारत का राष्ट्रीय जलीय जीव कौन-सा है?",options:["नीली व्हेल","गंगा नदी डॉल्फिन","मगरमच्छ","कछुआ"],answer:1,explanation:"गंगा नदी डॉल्फिन भारत का राष्ट्रीय जलीय जीव है।"},
{category:"सामान्य ज्ञान",q:"भारत का राष्ट्रीय गीत ‘वंदे मातरम्’ किसने लिखा?",options:["रवीन्द्रनाथ टैगोर","बंकिमचंद्र चट्टोपाध्याय","महात्मा गांधी","सुभाषचंद्र बोस"],answer:1,explanation:"‘वंदे मातरम्’ की रचना बंकिमचंद्र चट्टोपाध्याय ने की थी।"}
];

const CATEGORIES=["सभी विषय","इतिहास","भूगोल","संविधान","विज्ञान","खेल","कंप्यूटर","अर्थव्यवस्था","सामान्य ज्ञान"];
let selectedCategory="सभी विषय",quiz=[],index=0,score=0,answered=false,userAnswers=[];
document.getElementById("year").textContent=new Date().getFullYear();
document.getElementById("totalQ").textContent=QUESTIONS.length;
function renderCategories(){
 const box=document.getElementById("categories");box.innerHTML="";
 CATEGORIES.forEach(c=>{const b=document.createElement("button");b.className="category"+(c===selectedCategory?" active":"");b.textContent=c;b.onclick=()=>{selectedCategory=c;renderCategories()};box.appendChild(b)});
}
renderCategories();
function startQuiz(){
 let pool=selectedCategory==="सभी विषय"?[...QUESTIONS]:QUESTIONS.filter(q=>q.category===selectedCategory);
 if(!pool.length){alert("इस विषय में अभी प्रश्न उपलब्ध नहीं हैं।");return}
 if(document.getElementById("mode").value==="shuffle")pool.sort(()=>Math.random()-.5);
 const n=Math.min(Number(document.getElementById("count").value),pool.length);
 quiz=pool.slice(0,n);index=0;score=0;userAnswers=[];answered=false;
 document.getElementById("home").style.display="none";document.getElementById("result").style.display="none";document.getElementById("quiz").style.display="block";showQuestion();
}
function showQuestion(){
 const q=quiz[index];answered=false;
 document.getElementById("progressText").textContent=`प्रश्न ${index+1}/${quiz.length}`;
 document.getElementById("scoreText").textContent=`स्कोर: ${score}`;
 document.getElementById("progressBar").style.width=`${index/quiz.length*100}%`;
 document.getElementById("subjectLabel").textContent="विषय: "+q.category;
 document.getElementById("questionText").textContent=q.q;
 document.getElementById("feedback").style.display="none";
 document.getElementById("nextBtn").disabled=true;
 document.getElementById("nextBtn").textContent=index===quiz.length-1?"रिजल्ट देखें":"अगला प्रश्न →";
 const opts=document.getElementById("options");opts.innerHTML="";
 q.options.forEach((o,i)=>{const b=document.createElement("button");b.className="option";b.textContent=["A","B","C","D"][i]+". "+o;b.onclick=()=>chooseAnswer(i);opts.appendChild(b)});
}
function chooseAnswer(choice){
 if(answered)return;answered=true;const q=quiz[index],buttons=[...document.querySelectorAll(".option")];
 buttons.forEach((b,i)=>{b.disabled=true;if(i===q.answer)b.classList.add("correct");else if(i===choice)b.classList.add("wrong")});
 const ok=choice===q.answer;if(ok)score++;
 userAnswers.push({choice,correct:q.answer,ok});
 const f=document.getElementById("feedback");f.style.display="block";f.textContent=(ok?"✅ सही जवाब! ":"❌ सही उत्तर: "+q.options[q.answer]+". ")+q.explanation;
 document.getElementById("scoreText").textContent=`स्कोर: ${score}`;document.getElementById("nextBtn").disabled=false;
}
function nextQuestion(){if(!answered)return;if(index<quiz.length-1){index++;showQuestion()}else showResult()}
function showResult(){
 document.getElementById("quiz").style.display="none";document.getElementById("result").style.display="block";
 const total=quiz.length,wrong=total-score,pct=Math.round(score/total*100);
 document.getElementById("finalScore").textContent=`${score}/${total}`;
 document.getElementById("correctCount").textContent=score;document.getElementById("wrongCount").textContent=wrong;document.getElementById("percent").textContent=pct+"%";
 document.getElementById("resultMessage").textContent=pct>=80?"शानदार! आपकी तैयारी अच्छी चल रही है।":pct>=50?"अच्छा प्रयास! नियमित अभ्यास जारी रखें।":"कोई बात नहीं, गलतियों से सीखकर फिर कोशिश करें।";
 const r=document.getElementById("review");r.innerHTML="";
 quiz.forEach((q,i)=>{const a=userAnswers[i];const d=document.createElement("div");d.className="review-item";const h=document.createElement("b");h.textContent=`${i+1}. ${q.q}`;const p=document.createElement("p");p.className="muted";p.textContent=`आपका उत्तर: ${q.options[a.choice]} | सही उत्तर: ${q.options[q.answer]}`;const e=document.createElement("p");e.textContent=q.explanation;d.append(h,p,e);r.appendChild(d)});
}
function quitQuiz(){if(confirm("क्या आप क्विज़ छोड़ना चाहते हैं?"))goHome()}
function goHome(){document.getElementById("home").style.display="block";document.getElementById("quiz").style.display="none";document.getElementById("result").style.display="none"}
</script>
</body>
</html>

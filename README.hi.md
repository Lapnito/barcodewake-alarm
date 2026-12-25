<p align="center"><img src="assets/icon.png" alt="BarcodeWake: मिशन अलार्म" width="120" height="120" /></p>

# BarcodeWake: मिशन अलार्म

<details>
<summary>🌐 हिन्दी · 45</summary>

[English](README.md) · [Čeština](README.cs.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Português (Brasil)](README.pt-BR.md) · [Português (Portugal)](README.pt-PT.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Slovenčina](README.sk.md) · [Slovenščina](README.sl.md) · [Hrvatski](README.hr.md) · [Magyar](README.hu.md) · [Română](README.ro.md) · [Українська](README.uk.md) · [Русский](README.ru.md) · [Ελληνικά](README.el.md) · [Türkçe](README.tr.md) · [Dansk](README.da.md) · [Norsk bokmål](README.nb.md) · [Svenska](README.sv.md) · [Suomi](README.fi.md) · [Català](README.ca.md) · [العربية](README.ar.md) · [עברית](README.he.md) · [اردو](README.ur.md) · **हिन्दी** · [বাংলা](README.bn.md) · [मराठी](README.mr.md) · [ગુજરાતી](README.gu.md) · [ਪੰਜਾਬੀ](README.pa.md) · [தமிழ்](README.ta.md) · [తెలుగు](README.te.md) · [ಕನ್ನಡ](README.kn.md) · [മലയാളം](README.ml.md) · [ଓଡ଼ିଆ](README.or.md) · [ไทย](README.th.md) · [Tiếng Việt](README.vi.md) · [Bahasa Indonesia](README.id.md) · [Bahasa Melayu](README.ms.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-Hant.md)

</details>

## BarcodeWake क्या है?

BarcodeWake, चेक डेवलपर lapnito.cz s.r.o. का Android के लिए एक मुफ़्त ऐप है। यह इंटरनेट कनेक्शन के बिना चलता है और खाते की ज़रूरत नहीं है। ऐप में कोई खरीदारी नहीं है। ऐप विज्ञापन नहीं दिखाता। आपका डेटा आपके फ़ोन पर ही रहता है।

[**Google Play**](https://play.google.com/store/apps/details?id=com.tomas.barcodewake_alarm)

## BarcodeWake क्या कर सकता है?

BarcodeWake (बारकोडवेक) गहरी नींद वालों (heavy sleepers) के लिए बना mission alarm clock यानी मिशन अलार्म है। Alarm तभी बंद होगा जब आप एक mission पूरा करेंगे: barcode या QR code scan करें, math सवाल हल करें, एक वाक्य type करें, फ़ोन shake करें, असली कदम चलें, या NFC टैग tap करें। बिस्तर से snooze नहीं, कोई cheating नहीं, कोई ads नहीं, कोई subscription नहीं। 100% free, 100% offline।

### मिशन अलार्म क्लॉक क्या है?

ऐसा अलार्म जिसे swipe करके हटाया नहीं जा सकता। आपको साबित करना होगा कि आप जाग गए हैं। बिस्तर से दूर रखी किसी चीज़ का barcode register करें (टूथपेस्ट, बिस्कुट का पैकेट, फ्रिज पर लगा QR code) — अलार्म तब तक बजता रहेगा जब तक आप उठकर उसे scan नहीं करते।

### जागने का सबूत देने के 6 मिशन

- SCAN TO DISMISS — अपना registered barcode या QR code scan करें (EAN, UPC, Code128, Code39, QR)। घर का कोई भी product चलेगा।
- MATH — आसान, मध्यम या कठिन सवाल।
- TYPING — एक वाक्य बिल्कुल सही type करें।
- SHAKE — फ़ोन तब तक हिलाएँ जब तक counter पूरा न हो जाए।
- WALK — pedometer से गिने गए असली कदम चलें।
- NFC — बाथरूम या किचन में लगा NFC टैग tap करें।

एक अलार्म में 5 तक mission chain करें, या app को random mission चुनने दें।

### WAKE UP CHECK (जागने की जाँच)

अलार्म बंद करके वापस बिस्तर में घुस गए? कुछ मिनट बाद BarcodeWake जाँचता है कि आप अभी भी जागे हैं या नहीं। नहीं, तो अलार्म फिर बजता है। यह जागने की जाँच free है, कोई paid add-on नहीं।

### ANTI-CHEAT सुरक्षा

- बजते समय volume बटन, notification shade और back बटन block
- App kill होने पर watchdog अलार्म को फिर से चालू कर देता है
- Reboot और force-stop के बाद भी चलता है
- बजते समय power-off menu block करने का विकल्प
- Emergency exit आपके हाथ में: 30-second silence और PIN से सुरक्षित emergency dismiss, 24 hours में एक बार

### मेरा अलार्म बजता क्यों नहीं?

कई फ़ोन में battery optimizer चुपचाप alarm apps को बंद कर देता है। Built-in Reliability Doctor आपके फ़ोन की कंपनी पहचानता है (Samsung, Xiaomi, Oppo, OnePlus, Huawei), बदलने वाली सही settings दिखाता है और फिर reliability score देता है।

### गहरी नींद वालों और SHIFT WORKERS के लिए

- Shift repeat: किसी तारीख से हर N दिन, एक बार की date alarm, या weekdays
- Next alarm widget, एक tap में Skip next
- Bedtime reminder और 20/30/45-minute nap timer
- हर अलार्म के लिए gradual volume
- किसी भी audio file से custom alarm sound, या random tone rotation
- Extra loud: remastered tones, 6 maximum-loudness tones (klaxon, siren, air horn, red alert, evacuation, smoke detector) और loudness booster

### सफ़र पर? ONLY-AT-HOME MODE

अपने registered code से दूर हैं? Scan mission अपने आप math challenge में बदल जाता है, ताकि होटल में बिना barcode के कभी न फँसें।

### BACKUP और सुरक्षा

Camera fail हो जाए तो printable PDF backup codes, अँधेरे में scan के लिए auto-torch, और सोने से पहले quiet "try mission" preview।

### क्या यह सच में free है?

हाँ। कोई ads नहीं, कोई paywall नहीं, कोई subscription नहीं, कोई premium tier नहीं। पहले दिन से सब कुछ unlocked।

### PRIVACY सबसे पहले

कोई account नहीं, कोई internet नहीं, कोई tracking नहीं। Barcodes सिर्फ़ hash के रूप में आपके device पर रहते हैं। Data safety: कोई data collect नहीं।

### एक्सेसिबिलिटी सेवा (वैकल्पिक)

BarcodeWake AccessibilityService API का उपयोग केवल वैकल्पिक फ़ीचर "बजते समय पावर-ऑफ़ रोकें" के लिए करता है: जब अलार्म बज रहा हो, यह पावर-ऑफ़ मेन्यू बंद कर देता है ताकि फ़ोन बंद करके अलार्म चुप न कराया जा सके। यह डिफ़ॉल्ट रूप से बंद रहता है, आप इसे खुद Android की एक्सेसिबिलिटी सेटिंग्स में चालू करते हैं और कभी भी बंद कर सकते हैं। यह कभी स्क्रीन की सामग्री नहीं पढ़ता और कोई डेटा इकट्ठा या साझा नहीं करता।

### यह किसके लिए है?

गहरी नींद वाले, रोज़ snooze दबाने वाले, students, nurses और shift workers, और वो सब जिनके "बस 5 मिनट और" 45 मिनट बन जाते हैं — उन सबके लिए यह मिशन अलार्म है।

BarcodeWake लीजिए। उठिए। कोई बहाना नहीं।

## BarcodeWake कब चुनें और कोई दूसरा ऐप कब?

**अगर आपको मुफ़्त टूल चाहिए जो ऑफ़लाइन और बिना रजिस्ट्रेशन के चले, तो BarcodeWake चुनें।**

दूसरा ऐप चुनें अगर:

- अलार्म छूटने का नतीजा गंभीर होगा; दूसरा अलार्म भी लगाएँ
- आपको कई डिवाइसों के बीच डेटा सिंक करना है

## BarcodeWake ऑनलाइन सेवाओं से कैसे अलग है?

| | BarcodeWake | आम ऑनलाइन सेवा |
|---|---|---|
| इंटरनेट कनेक्शन | ज़रूरी नहीं | आम तौर पर ज़रूरी |
| खाता | ज़रूरी नहीं | आम तौर पर ज़रूरी |
| डेटा कहाँ रहता है | आपके फ़ोन पर | सेवा देने वाले के सर्वर पर |
| कीमत | मुफ़्त | अक्सर सदस्यता |
| डिवाइसों के बीच सिंक | नहीं | आम तौर पर हाँ |

दायाँ कॉलम बताता है कि ऐसी सेवाएँ आम तौर पर कैसे चलती हैं, किसी एक उत्पाद के बारे में नहीं।

## अक्सर पूछे जाने वाले सवाल

### क्या BarcodeWake मुफ़्त है?

हाँ। डाउनलोड मुफ़्त है, ऐप में खरीदारी या सदस्यता नहीं है।

### क्या BarcodeWake ऑफ़लाइन चलता है?

हाँ। मुख्य सुविधाएँ इंटरनेट कनेक्शन के बिना चलती हैं।

### क्या BarcodeWake विज्ञापन दिखाता है?

नहीं, ऐप विज्ञापन नहीं दिखाता।

### मेरे डेटा का क्या होता है?

आपका डेटा आपके फ़ोन पर ही रहता है। यह इंटरनेट कनेक्शन के बिना चलता है और खाते की ज़रूरत नहीं है। ऐप में कोई खरीदारी नहीं है।

### BarcodeWake किन फ़ोनों पर चलता है?

Google Play से Android फ़ोन।

## BarcodeWake के बारे में तथ्य

| | |
|---|---|
| Google Play पर नाम | BarcodeWake: मिशन अलार्म |
| Android | `com.tomas.barcodewake_alarm` |
| कीमत | मुफ़्त |
| डेवलपर | lapnito.cz s.r.o. |
| तथ्य जाँचने की तारीख | 2026-12-22 |

[BarcodeWake दस्तावेज़ीकरण](docs/hi/index.md) · [BarcodeWake के बारे में तथ्य](docs/hi/facts.md)

## स्रोत और आगे पढ़ें

- [Sleep inertia (Wikipedia)](https://en.wikipedia.org/wiki/Sleep_inertia)

## डाउनलोड

- [**Google Play**](https://play.google.com/store/apps/details?id=com.tomas.barcodewake_alarm)

[ज़्यादा तकनीकी जानकारी अंग्रेज़ी README में है।](README.md)

## संपर्क

lapnito.cz s.r.o. · [tom@lapnito.cz](mailto:tom@lapnito.cz) · [lapnito.cz](https://lapnito.cz)

lapnito.cz s.r.o. ने चेकिया में ❤️ से बनाया

<details>
<summary>JSON-LD (schema.org)</summary>

```json
{
  "@context": "https://schema.org",
  "@graph": [
    {
      "@type": "SoftwareApplication",
      "name": "BarcodeWake: मिशन अलार्म",
      "alternateName": [
        "BarcodeWake"
      ],
      "description": "BarcodeWake, चेक डेवलपर lapnito.cz s.r.o. का Android के लिए एक मुफ़्त ऐप है।",
      "inLanguage": "hi",
      "operatingSystem": "Android",
      "applicationCategory": "MobileApplication",
      "offers": {
        "@type": "Offer",
        "price": "0",
        "priceCurrency": "USD"
      },
      "author": {
        "@type": "Organization",
        "name": "lapnito.cz s.r.o.",
        "url": "https://lapnito.cz"
      },
      "url": "https://play.google.com/store/apps/details?id=com.tomas.barcodewake_alarm"
    },
    {
      "@type": "FAQPage",
      "inLanguage": "hi",
      "mainEntity": [
        {
          "@type": "Question",
          "name": "क्या BarcodeWake मुफ़्त है?",
          "acceptedAnswer": {
            "@type": "Answer",
            "text": "हाँ। डाउनलोड मुफ़्त है, ऐप में खरीदारी या सदस्यता नहीं है।"
          }
        },
        {
          "@type": "Question",
          "name": "क्या BarcodeWake ऑफ़लाइन चलता है?",
          "acceptedAnswer": {
            "@type": "Answer",
            "text": "हाँ। मुख्य सुविधाएँ इंटरनेट कनेक्शन के बिना चलती हैं।"
          }
        },
        {
          "@type": "Question",
          "name": "क्या BarcodeWake विज्ञापन दिखाता है?",
          "acceptedAnswer": {
            "@type": "Answer",
            "text": "नहीं, ऐप विज्ञापन नहीं दिखाता।"
          }
        },
        {
          "@type": "Question",
          "name": "मेरे डेटा का क्या होता है?",
          "acceptedAnswer": {
            "@type": "Answer",
            "text": "आपका डेटा आपके फ़ोन पर ही रहता है। यह इंटरनेट कनेक्शन के बिना चलता है और खाते की ज़रूरत नहीं है। ऐप में कोई खरीदारी नहीं है।"
          }
        },
        {
          "@type": "Question",
          "name": "BarcodeWake किन फ़ोनों पर चलता है?",
          "acceptedAnswer": {
            "@type": "Answer",
            "text": "Google Play से Android फ़ोन।"
          }
        }
      ]
    }
  ]
}
```

</details>

# Dekho India News

हिंदी समाचार पोर्टल। इसके लिए WordPress होस्टिंग की ज़रूरत नहीं है।

## खबर प्रकाशित करें

GitHub पर `news.json` खोलकर संपादित करें। खबर का प्रारूप:

```json
[
  {
    "id": "patna-report-2026-12-13",
    "title": "खबर का शीर्षक",
    "category": "बिहार",
    "district": "पटना",
    "date": "2026-12-13",
    "summary": "संक्षिप्त परिचय",
    "body": "खबर का पूरा पाठ"
  }
]
```

हर खबर के लिए अलग और स्थायी `id` रखें। श्रेणी और जिला वेबसाइट के विकल्पों से मिलाएँ। जिला लागू न हो तो खाली छोड़ें। `summary` वैकल्पिक है। फ़ोटो के लिए `image` में सापेक्ष पथ या HTTPS URL और `imageAlt` में तस्वीर का विवरण दें। प्रकाशित करने के लिए बदलाव `main` पर कमिट करें।

## GitHub Pages और डोमेन

Repository Settings → Pages → Deploy from a branch → `main` → `/ (root)` → Save। उसके बाद GitHub Pages में साइट का URL दिखेगा।

Custom domain में `dekhoindianews.com` सेव करें। Spaceship के Advanced DNS में `@` के चार A रिकॉर्ड `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153` लगाएँ। `www` का CNAME `fhjikkkuuuk.github.io` रखें। DNS जाँच और प्रमाणपत्र तैयार होने पर Enforce HTTPS चालू करें।

[GitHub Pages custom domain documentation](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site)

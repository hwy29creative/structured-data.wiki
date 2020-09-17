```<script>
(function(){
  var data = {
  "@context": "https://schema.org",
  "@type": "Winery",
  "name": "[NAME OF VINEYARD]",
  "image": "[IMAGE URL]",
  "logo": "[LOGO URL]",
  "@id": "",
  "url": "[URL OF VINEYARD]",
  "telephone": "[PHONE NUMBER]",
  "founders": "[FOUNDERS]",
  "priceRange": "[HOW EXPENSIVE - $, $$, $$$, $$$$]",
  "servesCuisine": "[YES, NO - DO THEY SERVE FOOD]",
  "address": {
    "@type": "PostalAddress",
    "streetAddress": "[ADDRESS]",
    "addressLocality": "[CITY]",
    "addressRegion": "[STATE]",
    "postalCode": "[ZIP]",
    "addressCountry": "[COUNTRY]"
  },
  "geo": {
    "@type": "GeoCoordinates",
    "latitude": [LATITUDE],
    "longitude": [LONGITUDE]
  },
  "openingHoursSpecification": {
    "@type": "OpeningHoursSpecification",
    "dayOfWeek": [
      "Monday",
      "Tuesday",
      "Wednesday",
      "Thursday",
      "Friday",
      "Saturday",
      "Sunday"
    ],
    "opens": "[HOUR OPEN]",
    "closes": "[HOUR CLOSED]"
  },
  "sameAs": [
    "[INSTAGRAM URL]",
    "[FACEBOOK URL]",
    "[TWITTER URL]",
    "[YOUTUBE URL]"
  ]
}
  var script = document.createElement('script');
  script.type = "application/ld+json";
  script.innerHTML = JSON.stringify(data);
  document.getElementsByTagName('head')[0].appendChild(script); 
})(document);
</script>
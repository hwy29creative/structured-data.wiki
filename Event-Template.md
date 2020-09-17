```<script>
(function(){
  var data = {
  "@context": "https://schema.org",
  "@type": "Event",
  "name": "[NAME OF EVENT]",
  "description": "[DESCRIPTION]",
  "image": "[IMAGE URL]",
  "startDate": "[START DATE]",
  "endDate": "[ENDDATE]",
  "eventStatus": "https://schema.org/EventScheduled",
  "eventAttendanceMode": "https://schema.org/OfflineEventAttendanceMode",
  "location": {		
    "@type": "Place",
    "name": "[NAME OF LOCATION]",
    "address": {
      "@type": "PostalAddress",
      "streetAddress": "[ADDRESS]",
      "addressLocality": "[CITY]",
      "addressRegion": "[STATE]",
      "postalCode": "[ZIP]",
      "addressCountry": "[COUNTRY]"
    }
  },
  "offers": {
    "@type": "Offer",
    "name": "[NAME OF OFFER]",
    "price": "[TICKET PRICE]",
    "priceCurrency": "[CURRENCY]",
    "validFrom": "[DATE VALID FROM]",
    "url": "[URL OF EVENT]",
    "availability": "https://schema.org/InStock"
  }
}
  var script = document.createElement('script');
  script.type = "application/ld+json";
  script.innerHTML = JSON.stringify(data);
  document.getElementsByTagName('head')[0].appendChild(script); 
})(document);
</script>
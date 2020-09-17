```<script>
(function(){
  var data = {
  "@context": "https://schema.org/", 
  "@type": "Product", 
  "name": "[NAME OF PRODUCT]",
  "image": "[PRODUCT IMAGE URL]",
  "description": "[DESCRIPTION",
  "brand": "[NAME OF VINEYARD]",
  "sku": "[SKU]",
  "mpn": "[MPN]",  
  "offers": {
    "@type": "Offer",
    "url": "[URL]",
    "priceCurrency": "[CURRENCY]",
    "price": "[PRICE]",
    "priceValidUntil": "[DATE VALID UNTIL]",
    "availability": "https://schema.org/InStock",
    "itemCondition": "https://schema.org/NewCondition"
  },
  "aggregateRating": {
    "@type": "AggregateRating",
    "ratingValue": "[AGGREGATE RATING]",
    "bestRating": "[BEST RATING]",
    "worstRating": "[WORST RATING]",
    "ratingCount": "[HOW MANY RATINGS]",
    "reviewCount": "[HOW MANY REVIEWS]"
  },
  "review": {
    "@type": "Review",
    "name": "[NAME OF REVIEWER]",
    "reviewBody": "[TEXT OF REVIEW]",
    "reviewRating": {
      "@type": "Rating",
      "ratingValue": "[RATING VALUE]",
      "bestRating": "[BEST RATING BY REVIEWER]",
      "worstRating": "[WORST REVIEW BY REVIEWER]"
    },
    "datePublished": "[DATE PUBLISHED]",
    "author": {"@type": "Person", "name": "[NAME OF AUTHOR]"},
    "publisher": {"@type": "Organization", "name": "[REVIEW PUBLICATION]"}
  }
}
  var script = document.createElement('script');
  script.type = "application/ld+json";
  script.innerHTML = JSON.stringify(data);
  document.getElementsByTagName('head')[0].appendChild(script); 
})(document);
</script>
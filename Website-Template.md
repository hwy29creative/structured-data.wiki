```<script>
(function(){
  var data = {
  "@context": "https://schema.org/",
  "@type": "WebSite",
  "name": "[NAME OF VINEYARD]",
  "url": "[URL]",
  "potentialAction": {
    "@type": "SearchAction",
    "target": "{search_term_string}",
    "query-input": "required name=search_term_string"
  }
}
  var script = document.createElement('script');
  script.type = "application/ld+json";
  script.innerHTML = JSON.stringify(data);
  document.getElementsByTagName('head')[0].appendChild(script); 
})(document);
</script>

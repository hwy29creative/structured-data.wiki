```<script>
(function(){
  var data = {
  "@context": "https://schema.org",
  "@type": "BlogPosting",
  "mainEntityOfPage": {
    "@type": "WebPage",
    "@id": "[URL OF BLOG POST]"
  },
  "headline": "[HEADLINE]",
  "description": "[DESCRIPTION]",
  "image": "[IMAGE URL]",  
  "author": {
    "@type": "Person",
    "name": "[NAME OF AUTHOR]"
  },  
  "publisher": {
    "@type": "Organization",
    "name": "[NAME OF VINEYARD]",
    "logo": {
      "@type": "ImageObject",
      "url": "[IMAGE URL]",
      "width": [WIDTH],
      "height": [HEIGHT]
    }
  },
  "datePublished": "[DATE PUBLISHED]",
  "dateModified": "[DATE MODIFIED]"
}
  var script = document.createElement('script');
  script.type = "application/ld+json";
  script.innerHTML = JSON.stringify(data);
  document.getElementsByTagName('head')[0].appendChild(script); 
})(document);
</script>
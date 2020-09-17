```<script>
(function(){
  var data = {
  "@context": "https://schema.org/", 
  "@type": "Recipe", 
  "name": "[NAME OF RECIPE]",
  "image": "[RECIPE IMAGE URL]",
  "description": "[DESCRIPTION]",
  "keywords": "[TYPE OF FOOD]",
  "author": {
    "@type": "Person",
    "name": "[NAME OF AUTHOR]"
  },
  "datePublished": "[DATE PUBLISHED]",
  "prepTime": "[PREP TIME]",
  "cookTime": "[COOK TIME]", 
  "totalTime": "[TOTAL TIME]", 
  "recipeCategory": "[CATEGORY]", 
  "recipeCuisine": "[TYPE OF FOOD]", 
  "recipeYield": "[SERVINGS]", 
  "nutrition": {
    "@type": "NutritionInformation",
    "servingSize": "[SERVINGS SIZE]",
    "calories": "[CALORIES]",
    "fatContent": "[FAT CONTENT]"
  },
  "recipeIngredient": [
    "[INGREDIENT 1]",
    "[INGREDIENT 2]",
  ],
  "recipeInstructions": [{
    "@type": "HowToStep",
    "text": "[STEP 1]"
  },{
    "@type": "HowToStep",
    "text": "[STEP 2]"
  }],
  "aggregateRating": {
    "@type": "AggregateRating",
    "ratingValue": "[AGGREGATE RATING]",
    "bestRating": "[BEST RATING]",
    "worstRating": "[WORST RATING]",
    "ratingCount": "[NUMBER OF RATINGS]"
  }  
}
  var script = document.createElement('script');
  script.type = "application/ld+json";
  script.innerHTML = JSON.stringify(data);
  document.getElementsByTagName('head')[0].appendChild(script); 
})(document);
</script>
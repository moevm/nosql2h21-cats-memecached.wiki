## Cat
**Endpoint**: /cats <br/>
**Method**: GET <br/>
**Returns**: List of Cats

**Endpoint**: /cats/breed_name <br/>
**Example**: /cats/Abyssinian <br/>
**Method**: GET <br/>
**Returns**: A cat by given breed if exists

**Endpoint**: /cats <br/>
**Method**: POST <br/>
**Body**: jsoned cat <br/>
**Body example**:
```
    {
        "breedName": "Test cat",
        "care": "wibble",
        "characteristics": {
            "affectionateWithFamily": 3,
            "amountOfShedding": 3,
            "easyToGroom": 3,
            "generalHealth": 2,
            "intelligence": 5,
            "kidFriendly": 5,
            "petFriendly": 5,
            "potentialForPlayfulness": 5
        },
        "childrenAndPets": "woble",
        "colorAndGrooming": "wable",
        "health": "yip",
        "history": "yup",
        "personality": "yop",
        "roundImgUrl": "https://cattime.com/assets/uploads/2011/12/file_2678_Abyssinian-cat-breed.jpg",
        "shortDescription": "cup",
        "size": "ryp",
        "vitalStats": {
            "length": "12 to 16 inches",
            "lifeSpan": "9 to 15 years",
            "origin": "Southeast Asia",
            "weight": "6 to 10 pounds"
        }
    }
```
**Result**: Adds the cat and returns a status code

**Endpoint**: /cats/filter <br/>
**Method**: POST <br/>
**Body**: cat query (see below) <br/>
**Body example**:
```
{
  "filters": [
    {
      "min": 2,
      "max": 5,
      "localized": "affectionateWithFamily"
    },
    {
      "min": 5,
      "max": 5,
      "localized": "generalHealth"
    }
  ]
}
```
Could be used only with integer-valued characteristics (see Cat's schema). <br/>
**Returns**: A list of filtered cats

**Endpoint**: /cats/import <br/>
**Method**: POST <br/>
**Body**: cats json to import (will erase the existing cat records) <br/>
**Returns**: Status code

**Endpoint**: /cats/export <br/>
**Method**: GET <br/>
**Returns**: json string

## Memcached

**Endpoint**: /memcached/dump <br/>
**Method**: GET <br/>
**Returns**: A dump of stored in Memcached key-value pairs. <br/>
**Return result example**:
```
{
  "Test_cat.color_and_grooming" : "wable",
  "affectionate_with_family.3" : "Test_cat",
  "kid_friendly.5" : "Test_cat",
  "Test_cat.affectionate_with_family" : "3",
  "life_span.9_to_15_years" : "Test_cat",
  "Test_cat.easy_to_groom" : "3",
  "Test_cat.general_health" : "2",
  "Test_cat.health" : "yip",
  "Test_cat.pet_friendly" : "5",
  "origin.Southeast_Asia" : "Test_cat",
  "Test_cat.short_description" : "cup",
  "Test_cat.kid_friendly" : "5",
  "Test_cat.personality" : "yop",
  "Test_cat.potential_for_playfulness" : "5",
  "Test_cat.breed_name" : "Test cat",
  "potential_for_playfulness.5" : "Test_cat",
  "Test_cat.intelligence" : "5",
  "Test_cat.round_img_url" : "https://cattime.com/assets/uploads/2011/12/file_2678_Abyssinian-cat-breed.jpg",
  "all_cats" : "Test_cat",
  "length.12_to_16_inches" : "Test_cat",
  "Test_cat.care" : "wibble",
  "easy_to_groom.3" : "Test_cat",
  "Test_cat.length" : "12 to 16 inches",
  "Test_cat.children_and_pets" : "woble",
  "intelligence.5" : "Test_cat",
  "Test_cat.amount_of_shedding" : "3",
  "general_health.2" : "Test_cat",
  "weight.6_to_10_pounds" : "Test_cat",
  "amount_of_shedding.3" : "Test_cat",
  "Test_cat.history" : "yup",
  "Test_cat.size" : "ryp",
  "Test_cat.weight" : "6 to 10 pounds",
  "Test_cat.life_span" : "9 to 15 years",
  "Test_cat.origin" : "Southeast Asia",
  "pet_friendly.5" : "Test_cat"
}
```

**Endpoint**: /memcached/import <br/>
**Method**: POST <br/>
**Body**: key-value json map (see below) <br/>
**Returns**: Status code
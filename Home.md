#Recipe Storage Service
The purpose of this webservice is storing recipes in a database and retrieving them.  

## WSDL location 
``` https://isdemm-recipe-storage-service.herokuapp.com?wsdl ```   

#Objects

## Ingredient
The  *Ingredient* is a product which is used in a certain quantity to prepare a *Recipe*. It has the following fields:  
* id: an unique id
* name: name of the product
* brand: manufacturer of the product
* kcal: calories in kcal
* serving_size_quantity: how much of the product is needed for preparing a recipe
* serving_size_unit: the unit in which the quantity of the product is measured
* serving_weight: the weight of the product in gram

```
<xs:complexType name="ingredient">
    <xs:sequence>
        <xs:element name="name" type="xs:string"/>
        <xs:element name="brand" type="xs:string"/>
        <xs:element name="kcal" type="xs:double"/>
        <xs:element name="serving_size_quantity" type="xs:double"/>
        <xs:element name="serving_size_unit" type="xs:string"/>
        <xs:element name="serving_weight" type="xs:int"/>
    </xs:sequence>
    <xs:attribute name="id" type="xs:int"/>
</xs:complexType>
```  

##Recipe
The *Recipe* contains information about a meal:
* id: an unique id
* name: the name of the recipe
* db_name: the name of the recipe without special characters to facilitate database searches, for example 
if the name of the recipe contains the word "*ragù*", the recipe can be searched by typing "*ragu*" (without the accent)
* kcal: the calories of the entire recipe, for all servings
* num_servings: the number of servings
* ingredients: a list of *Ingredients* needed for preparing the recipe
* preparation_instructions: the preparation instructions
* author: the author of the recipe (or the id of the author)  

```
<xs:complexType name="recipe">
    <xs:sequence>
        <xs:element name="name" type="xs:string"/>
        <xs:element name="kcal" type="xs:double"/>
        <xs:element name="num_servings" type="xs:int"/>
        <xs:element name="ingredients" type="ingredient" maxOccurs="unbounded" minOccurs="0"/>
        <xs:element name="preparation_instructions" type="xs:string"/>
        <xs:element name="author" type="xs:string"/>
    </xs:sequence>
    <xs:attribute name="id" type="xs:int"/>
</xs:complexType>
```  
 
#Methods
```Recipe storeRecipe(Recipe recipe)```  
Stores the recipe in the database.  

```List<Recipe> getRecipes(String searchterm, String author)```  
Get all recipes of the specified author containting the *searchterm* in their name. If the author is 'null' all recipes are scanned.

```Recipe getRecipeById(int recipe_id)```  
Gets a recipe by its id.  

```Recipe addIngredient(Recipe rec, Ingredient ingr)```  
Adds the ingredient *ingr* to the recipe *rec* and returns the updated recipe. Adding an ingredient also updates the kcal 
field of the recipe. 

```Recipe removeIngredient(Recipe rec, Ingredient ingr)```  
Removes the ingredient *ingr* from the recipe *rec* and returns the updated recipe. Removing an ingredient also updates the kcal field of the recipe. 
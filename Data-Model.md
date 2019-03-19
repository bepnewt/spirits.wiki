Note: All entities will have audit columns that auto update.  Implement IAuditedEntity (

## IAuditedEntity
ID bigint
* CreateTime datetime2
* UpdateTime datetime2
* CreateUser string(100)
* UpdateUser string(100)

## Cocktail
* Name string(100)
* Description string(512)

## Recipe
* Name string(100)
* Description string(512)
* CocktailId long

## RecipeIngredient
* RecipeId long
* Ingredient long
* MeasureType long
* MeasureAmount decimal

## Ingredient
* Name string(100)
* Description string(512)
* MeasureId long
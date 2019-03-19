Note: All entities will have audit columns that auto update and implement IAuditedEntity.

## IAuditedEntity
* Id long
* CreateTime datetime
* UpdateTime datetime
* CreateUser string(100)
* UpdateUser string(100)

## Cocktail
* Name string(100)
* Description string(512)

## Recipe
* Name string(100)
* Description string(512)
* CocktailId long
* Instruction string(4000)

## RecipeIngredient
* RecipeId long
* Ingredient long
* MeasureTypeId long
* MeasureAmount decimal

## Ingredient
* Name string(100)
* Description string(512)

## MeasureType
* Name
* Abbreviation
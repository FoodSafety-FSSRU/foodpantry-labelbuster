# Label Buster — Refactor Specification

> Purpose: capture the behaviour of the current Form.io Label Buster app so it can be
> rebuilt without Form.io. Everything below is extracted from the source of truth,
> `json/stage-json/foodPantry.json` (the versioned copy of the live Form.io forms).
>
> Two forms drive the app:
> - **`labelBuster`** — the wizard the user fills in (questions + branching logic).
> - **`labelBusterPdf`** — the summary rendered to PDF (currently by Form.io's server;
>   in the refactor the app should generate this itself, which also eliminates the
>   double-content bug, a Form.io PDF-renderer defect).
>
> Notes for the rebuild:
> - Radio values are stored as strings `"true"`/`"false"` (not booleans).
> - "custom JS condition" / inline `{{ }}` logic must be re-implemented as app code
>   (see the original JSON for the exact expressions).
> - The PDF sections must render **once** each (the current doubling is the bug being retired).

---
# Label Buster — Wizard Questions & Logic Spec

_Extracted from `json/stage-json/foodPantry.json` (form `labelBuster`, 11 pages)._


## Page 1: Overview  `(page1)`

- **[textfield]** `environment` 
  - Q: environment
- **[textfield]** `formEnv` 
  - Q: formEnv
- **[textfield]** `sendEmail` 
  - Q: sendEmail
- **[textfield]** `adminEmail` 
  - Q: adminEmail
- **[textfield]** `parent` 
  - Q: parent
- **[textfield]** `children` 
  - Q: children
- **[textfield]** `downloadPdf` 
  - Q: downloadPDF

## Page 2: Terms of use  `(page2)`

- **[checkbox]** `lbtermsAndConditions` **required**
  - Q: I have read and accept the terms of use for Label Buster

## Page 3: About food labels  `(page3)`

_(informational page — no input questions)_


## Page 4: Limitations  `(page4)`

- **[radio]** `limitationOne` **required**
  - Q: Is your food: * an alcoholic drink a formulated caffeinated drink , an electrolyte drink a drink made from cereals, nuts, and/or seeds a drink base (solid or liquid) that is used to make any of the drinks above?
  - Options: Yes=true / No=false
- **[radio]** `limitationTwo` **required**
  - Q: Is your food a special purpose food ?
  - Options: Yes=true / No=false
- **[radio]** `limitationThree` **required**
  - Q: Is your food a novel food or does it contain an ingredient that is a novel food?
  - Options: Yes=true / No=false
- **[radio]** `limitationFour` **required**
  - Q: Does your food contain ingredients that are produced from gene technology, or is your food a genetically modified food ?
  - Options: Yes=true / No=false
- **[radio]** `limitationFive` **required**
  - Q: Is your food an irradiated food ?
  - Options: Yes=true / No=false
- **[radio]** `limitationSix` **required**
  - Q: Do you make a claim about your food?
  - Options: Yes=true / No=false

## Page 5: Food name  `(page5)`

- **[radio]** `doesYourFoodNameOrLabelHighlightAnIngredient` **required**
  - Q: Does your food name, or label, highlight an ingredient?
  - Options: Yes=true / No=false
- **[radio]** `isYourFoodOneOfTheFollowing` **required**
  - Q: Is your food one of the following:
  - Options: Yes=true / No=false
- **[textfield]** `foodName` **required**
  - Q: Food name
  - Logic: hide when `isYourFoodOneOfTheFollowing` == `None`
- **[textfield]** `productDescription` 
  - Q: Description
  - Logic: hide when `isYourFoodOneOfTheFollowing` == `None`

## Page 6: Business details  `(page6)`

- **[textfield]** `businessName` **required**
  - Q: Business name This is the name of the food business that is the supplier, manufacturer, packer, vendor or importer of the food.
- **[address]** `address` **required**
  - Q: Business address A business address is the street address, or a description of the location, of the premises, where the business is operating in Australia. A post office box or similar is not allowed.
  - Logic: show when `cantFindTheAddressEnterItManually` == `false`
- **[textfield]** `address1` 
  - Q: Address 1
  - Logic: custom JS condition
- **[textfield]** `address2` 
  - Q: Address 2
  - Logic: custom JS condition
- **[textfield]** `city` 
  - Q: City
  - Logic: custom JS condition
- **[textfield]** `state` 
  - Q: State
  - Logic: custom JS condition
- **[textfield]** `country` 
  - Q: Country
  - Logic: custom JS condition
- **[textfield]** `zip` 
  - Q: Zip Code
  - Logic: custom JS condition
- **[textfield]** `addressLine1` **required**
  - Q: Address line 1
- **[textfield]** `addressLine2` 
  - Q: Address line 2
- **[textfield]** `addressLine3` **required**
  - Q: Suburb, town or city
- **[select]** `state1` **required**
  - Q: State
  - Options: Australian Capital Territory=ACT / New South Wales=NSW / Northern Territory=NT / Queensland=QLD / South Australia=SA / Tasmania=TAS / Victoria=VIC / Western Australia=WA
- **[number]** `postcode` **required**
  - Q: Postcode
- **[checkbox]** `cantFindTheAddressEnterItManually` 
  - Q: Can’t find the address? Enter it manually.

## Page 7: Date marks  `(page8)`

- **[radio]** `shelfLife` **required**
  - Q: Does your food have a shelf life of more than 2 years? * For example: Apricot jam in a bottle that has been heat treated Canned peaches
  - Options: Yes=true / No=false
- **[radio]** `foodBread` **required**
  - Q: Is your food bread, with a shelf life of less than 7 days? *
  - Options: Yes=true / No=false
  - Logic: hide when `shelfLife` == `None`
- **[radio]** `healthAndSafety` **required**
  - Q: Does your food need to be eaten before a certain date because of health and safety? * For example: Food that may contain bacteria that will grow at fridge temperatures (e.g.: Listeria) Perishable ready-to-eat food that will spoil (become mouldy, rancid or soured) before it becomes unsafe (e.g.: deli
  - Options: Yes=true / No=false
  - Logic: hide when `foodBread` == `None`
- **[radio]** `dateMarkFood` **required**
  - Q: What type of date mark do you need for your food? *
  - Options: Use-by date=Use by / Best-before date=Best before / Baked-on date=Baked On  / Baked-for date=Baked For / Do not need a date mark=No date field required
- **[textfield]** `bestDate` 
  - Q: Date
  - Logic: custom JS condition
- **[textfield]** `batch` 
  - Q: Lot Identification
  - Logic: custom JS condition
- **[textfield]** `noDateBatch` 
  - Q: No date mark lot id
  - Logic: custom JS condition

## Page 8: Storage and use  `(page9)`

- **[checkbox]** `storeInCoolDryConditions` 
  - Q: Store in cool dry conditions.
- **[checkbox]** `refrigerateAfterOpening` 
  - Q: Refrigerate after opening.
- **[checkbox]** `refrigerateAfterPurchase` 
  - Q: Refrigerate after purchase.
- **[checkbox]** `keepRefrigeratedAt` 
  - Q: Keep refrigerated at
- **[number]** `keepRefrigeratedAtMinimum` 
  - Q: Keep refrigerated at minimum
- **[number]** `keepRefrigeratedAtMaximum` 
  - Q: Keep refrigerated at maximum
- **[checkbox]** `keepRefrigeratedAtOrBelow` 
  - Q: Keep refrigerated at or below
- **[number]** `keepRefrigeratedAtOrBelowTemperature` 
  - Q: Keep refrigerated at or below temperature
- **[checkbox]** `keepFrozenSolid` 
  - Q: Keep frozen solid.
- **[checkbox]** `keepFrozenSolidUntilReadyToUse` 
  - Q: Keep frozen solid until ready to use.
- **[checkbox]** `otherPleaseEnter` 
  - Q: Other, please enter.
- **[textarea]** `otherPleaseEnterDetails` 
  - Q: Other please enter details
  - Logic: show when `storageConditions.otherPleaseEnter` == `true`
- **[checkbox]** `washBeforeUse` 
  - Q: Wash before use.
- **[checkbox]** `onceOpenedStoreInAnAirtightContainer` 
  - Q: Once opened, store in an airtight container.
- **[checkbox]** `shakeWellBeforeUse` 
  - Q: Shake well before use.
- **[checkbox]** `foodShouldBeDrainedBeforeConsumption` 
  - Q: Food should be drained before consumption.
- **[checkbox]** `onceOpenedKeepRefrigerated` 
  - Q: Once opened, keep refrigerated.
- **[checkbox]** `consumeWithin` 
  - Q: Consume within
- **[number]** `consumeWithinDaysOfOpening` 
  - Q: Consume within days of opening
- **[checkbox]** `thawBeforeCooking` 
  - Q: Thaw before cooking.
- **[checkbox]** `cookFromFrozen` 
  - Q: Cook from frozen.
- **[checkbox]** `onceThawedDoNotRefreeze` 
  - Q: Once thawed, do not refreeze.
- **[checkbox]** `onceThawedUseWithin` 
  - Q: Once thawed, use within
- **[number]** `onceThawedUseWithinHours` 
  - Q: Once thawed, use within hours
- **[checkbox]** `notSuitableForMicrowaveCooking` 
  - Q: Not suitable for microwave cooking.
- **[checkbox]** `thisIsARawProductAndMustBeCookedBeforeEating` 
  - Q: This is a raw product and must be cooked before eating.
- **[checkbox]** `cookUntilSteamingHotInTheMiddle` 
  - Q: Cook until steaming hot in the middle.
- **[checkbox]** `microwaveOn` 
  - Q: Microwave on
- **[textfield]** `microwavePower` 
  - Q: microwavePower
- **[textfield]** `microwaveOnPowerForMinutes` 
  - Q: Microwave on power for minutes
- **[checkbox]** `cautionContentsMayBeHotAfterHeating` 
  - Q: Caution, contents may be hot after heating.
- **[checkbox]** `cookFor` 
  - Q: Cook for
- **[number]** `cookForTime` 
  - Q: Cook for time
- **[number]** `cookForTimeAtTemperature` 
  - Q: Cook for time at temperature
- **[checkbox]** `allowToStandFor` 
  - Q: Allow to stand for
- **[number]** `allowToStandForMinutesBeforeServing` 
  - Q: Allow to stand for minutes before serving
- **[checkbox]** `doNotRefrigerateOrReheatOnceHeated` 
  - Q: Do not refrigerate or reheat once heated.
- **[checkbox]** `careHasBeenTakenToRemoveAllBonesFromThisProductHoweverSomeBonesMayRemain` 
  - Q: Care has been taken to remove all bones from this product, however some bones may remain.
- **[checkbox]** `otherDirectionsForUse` 
  - Q: Other directions for use, please enter.
- **[textarea]** `otherDirectionsForUseDetails` 
  - Q: Other directions for use details
  - Logic: show when `directionsForUse.otherDirectionsForUse` == `true`
- **[checkbox]** `cookingPreparationInstructions` 
  - Q: Cooking / preparation instructions, please enter.
- **[textarea]** `cookingPreparationInstructionsDetails` 
  - Q: Cooking preparation instructions details
  - Logic: show when `directionsForUse.cookingPreparationInstructions` == `true`

## Page 9: Ingredients  `(page10)`

- **[radio]** `isIngredient` **required**
  - Q: Do you mention an ingredient, category of ingredients or a part of the food in the name on the label ( characterising ingredients )?
  - Options: Yes=true / No=false
- **[radio]** `compundIng` **required**
  - Q: Do you use any compound ingredients to make your food?
  - Options: Yes=true / No=false
  - Logic: hide when `isIngredient` == `None`
- **[radio]** `altIngredient` **required**
  - Q: Do you sometimes replace an ingredient with an alternative ingredient to make your food?
  - Options: Yes=true / No=false
  - Logic: hide when `compundIng` == `None`
- **[radio]** `genericName` **required**
  - Q: Do you want to list an ingredient with a generic name?
  - Options: Yes=true / No=false
  - Logic: hide when `altIngredient` == `None`
- **[radio]** `foodAdditives` **required**
  - Q: Does your food contain any food additives?
  - Options: Yes=true / No=false
- **[radio]** `StatementOfIngredients` **required**
  - Q: Does your food contain any exempt ingredients that do not need to be included in a statement of ingredients?
  - Options: Yes=true / No=false
  - Logic: hide when `foodAdditives` == `None`
- **[datagrid]** `IngredientData` 
  - Q: To change the order of your ingredients: Click the button Drag and drop your ingredient
- **[textarea]** `ingredient` 
  - Q: Ingredients

## Page 10: Statements  `(page11)`

- **[checkbox]** `Gluten` 
  - Q: Cereals containing gluten For example, wheat, rye, barley, oats and spelt and their hybridised strains other than: where these substances are present in beer and spirits; or glucose syrups that are made from wheat starch and that: have been subject to a refining process that has removed gluten prote
- **[checkbox]** `Crustacea` 
  - Q: Crustacea
- **[checkbox]** `Egg` 
  - Q: Egg
- **[checkbox]** `Fish` 
  - Q: Fish Except for isinglass derived from swim bladders and used as a clarifying agent in beer or wine
- **[checkbox]** `Milk` 
  - Q: Milk Other than alcohol distilled from whey
- **[checkbox]** `Lupin` 
  - Q: Lupin
- **[checkbox]** `Peanuts` 
  - Q: Peanuts
- **[checkbox]** `Soybeans` 
  - Q: Soybeans Other than: soybean oil that has been degummed, neutralised, bleached and deodorised soybean derivatives that are a tocopherol or a phytosterol
- **[checkbox]** `Sesame` 
  - Q: Sesame seeds
- **[checkbox]** `Sulphites` 
  - Q: Sulphites added in concentrations of 10mg/kg or more
- **[checkbox]** `Tree_Nuts` 
  - Q: Tree nuts Other than coconut from the fruit of the palm Cocos nucifera.
- **[checkbox]** `eggsAndEggProducts` 
  - Q: Egg and egg products
  - Logic: custom JS condition
- **[checkbox]** `foodAdditivesAndFlavours` 
  - Q: Food additives and flavours
- **[checkbox]** `honeyAndBeeProducts` 
  - Q: Honey and bee products
- **[checkbox]** `legumesAndPulses` 
  - Q: Legumes and pulses
- **[checkbox]** `milkDairyAndDairyAlternatives` 
  - Q: Milk, dairy and dairy alternatives
- **[checkbox]** `oilsAndMargarine` 
  - Q: Oils and margarine
- **[checkbox]** `fishCrustaceaAndSeafood` 
  - Q: Fish, crustacea and seafood
- **[checkbox]** `foodContainingAlcohol` 
  - Q: Food containing alcohol
- **[checkbox]** `kavaAndKavaRoot` 
  - Q: Kava and kava root
- **[checkbox]** `meatAndMeatProducts` 
  - Q: Meat and meat products
- **[checkbox]** `nonAlcoholicDrinks` 
  - Q: Non-alcoholic drinks
- **[checkbox]** `saltAndSaltSubstitutes` 
  - Q: Salt and salt substitutes
  - Logic: custom JS condition
- **[checkbox]** `egg` 
  - Q: Unpasteurised egg products
  - Logic: show when `eggsAndEggProducts` == `true`
- **[checkbox]** `formed_fish` 
  - Q: Raw fish that has been formed to look like a cut or fillet of fish using a binding system, without the application of heat, whether coated or not.
  - Logic: show when `fishCrustaceaAndSeafood` == `true`
- **[checkbox]** `joined_fish` 
  - Q: Raw fish that has been joined to look like a cut or fillet of fish using a binding system, without the application of heat, whether coated or not.
  - Logic: show when `fishCrustaceaAndSeafood` == `true`
- **[checkbox]** `alcohol_10G100G` 
  - Q: Contains one or more of the following substances, either alone or in combination, at a level of, or in excess of 10 g/100 g
  - Logic: show when `foodAdditivesAndFlavours` == `true`
- **[checkbox]** `alcohol_25G100G` 
  - Q: Contains one or more of the following substances, either alone, or in combination, at a level or in excess of 25 g/100 g
  - Logic: show when `foodAdditivesAndFlavours` == `true`
- **[checkbox]** `alcohol_comb_10G100G` 
  - Q: Contains one or more of the following substances in combination at a level of or in excess of 10 g/100 g
  - Logic: show when `foodAdditivesAndFlavours` == `true`
- **[checkbox]** `aspartame` 
  - Q: Aspartame or aspartame-acesulphame salt
  - Logic: show when `foodAdditivesAndFlavours` == `true`
- **[checkbox]** `phytosterols` 
  - Q: Added phytosterols, phytostanols or their esters.
  - Logic: show when `foodAdditivesAndFlavours` == `true`
- **[checkbox]** `quinine` 
  - Q: Quinine
  - Logic: show when `foodAdditivesAndFlavours` == `true`
- **[checkbox]** `guarana` 
  - Q: Guarana or extracts of guarana
  - Logic: show when `foodAdditivesAndFlavours` == `true`
- **[checkbox]** `Alcohol` 
  - Q: A food that contains more than 1.15% alcohol by volume
  - Logic: show when `foodContainingAlcohol` == `true`
- **[textarea]** `ifSelectedAlcohol` 
  - Q: Alcohol content must be expressed in mL/100 g, mL/100 mL or as the percentage of alcohol by volume.
  - Logic: show when `statementsSummary.Alcohol` == `true`
- **[checkbox]** `bee_pollen` 
  - Q: Bee pollen
  - Logic: show when `honeyAndBeeProducts` == `true`
- **[checkbox]** `propolls` 
  - Q: Propolis
  - Logic: show when `honeyAndBeeProducts` == `true`
- **[checkbox]** `royal_jelly` 
  - Q: Royal jelly
  - Logic: show when `honeyAndBeeProducts` == `true`
- **[checkbox]** `kava_dry` 
  - Q: Dried or raw kava root
  - Logic: show when `kavaAndKavaRoot` == `true`
- **[checkbox]** `kava_root` 
  - Q: A beverage obtained by the aqueous suspension of kava root using cold water only, and not using any organic solvent
  - Logic: show when `kavaAndKavaRoot` == `true`
- **[checkbox]** `milk_falt` 
  - Q: Milk, or an equivalent beverage made from soy, that contains no more than 2.5% m/m fat.
  - Logic: show when `legumesAndPulses` == `true`
- **[checkbox]** `evaporated_milk` 
  - Q: Evaporated milk, dried milk, or an equivalent product made from soy, that, when reconstituted as a beverage according to directions for direct consumption, contains no more than 2.5% m/m fat.
  - Logic: show when `legumesAndPulses` == `true`
- **[checkbox]** `formed_meat` 
  - Q: Raw meat that has been formed to look like of a cut of meat, whether coated or not, using a binding system without the application of heat.
  - Logic: show when `meatAndMeatProducts` == `true`
- **[checkbox]** `joined_meat` 
  - Q: Raw meat that has been joined to look like of a cut of meat, whether coated or not, using a binding system without the application of heat.
  - Logic: show when `meatAndMeatProducts` == `true`
- **[checkbox]** `unpasteurised_milk` 
  - Q: Unpasteurised milk
  - Logic: show when `milkDairyAndDairyAlternatives` == `true`
- **[checkbox]** `unpasteurised_product` 
  - Q: Unpasteurised liquid milk products
  - Logic: show when `milkDairyAndDairyAlternatives` == `true`
- **[checkbox]** `soy_milk` 
  - Q: Milk, or an equivalent beverage made from soy, that contains no more than 2.5% m/m fat.
  - Logic: show when `milkDairyAndDairyAlternatives` == `true`
- **[checkbox]** `evap_milk` 
  - Q: Evaporated milk, dried milk, or an equivalent product made from soy, that, when reconstituted as a beverage according to directions for direct consumption, contains no more than 2.5% m/m fat.
  - Logic: show when `milkDairyAndDairyAlternatives` == `true`
- **[checkbox]** `cola_caffeine` 
  - Q: A cola beverage that contains added caffeine
  - Logic: show when `nonAlcoholicDrinks` == `true`
- **[checkbox]** `ingredient_caffeine` 
  - Q: A food that contains a cola beverage that also contains added caffeine as an ingredient.
  - Logic: show when `nonAlcoholicDrinks` == `true`
- **[checkbox]** `added_fluoride` 
  - Q: Bottled water presented that contains added fluoride
  - Logic: show when `nonAlcoholicDrinks` == `true`
- **[checkbox]** `edible_oil` 
  - Q: Edible oil where
  - Logic: show when `oilsAndMargarine` == `true`
- **[textarea]** `ifSelectedOil` 
  - Q: Describe the nature of the process:
  - Logic: show when `statementsSummary.edible_oil` == `true`
- **[checkbox]** `salt_subs` 
  - Q: Reduced sodium salt mixtures and salt substitutes
  - Logic: show when `saltAndSaltSubstitutes` == `true`
- **[textarea]** `ifSelectedSalt` 
  - Q: Enter the sodium and potassium content expressed per 100g. You may also include a declaration of the percentage reduction of sodium in the food, relative to salt.
  - Logic: show when `statementsSummary.salt_subs` == `true`

## Page 11: Your Label  `(page12)`

- **[email]** `toConfirmEmail` 
  - Q: Email your label information summary If you prefer, we can send you your label information summary by providing an email address below. Depending on your email provider, personal information may be transferred outside of Australia. By providing your email address, you voluntarily agree to this trans
- **[textfield]** `email` 
  - Q: Confirm email


# Label Buster — PDF Layout & Data Map

_Form `labelBusterPdf` (display: form). Each section below is one HTML block, in render order. The refactored app must reproduce these sections and bind the listed data fields._


## Data fields carried into the PDF (submission payload)

- `printDate` (textfield)
- `dateMarkFood` (textfield)
- `bestDate` (textfield)
- `email` (textfield)
- `date` (textfield)
- `secureToken` (textfield)
- `topicName` (textfield)
- `batch` (textfield)
- `noDateBatch` (textfield)
- `sendEmail` (textfield)
- `businessName` (textfield)
- `adminEmail` (textfield)
- `address` (textfield)
- `foodName` (textfield)
- `productDescription` (textfield)
- `uuid` (textfield)
- `parent` (textfield)
- `children` (textfield)
- `allergyDeclarations` (hidden)
- `storageConditions` (hidden)
- `statementsSummary` (hidden)
- `directionsForUse` (hidden)
- `addressDetails` (hidden)
- `IngredientData` (hidden)

## PDF sections (in order)


### 1. (layout/style block — no heading)  `(html45)`
- Data referenced: `printDate`

### 2. (layout/style block — no heading)  `(html)`

### 3. Your Label  `(html2)`

### 4. Product sheet  `(html3)`
- Data referenced: `foodName`, `productDescription`

### 5. Business details  `(html6)`
- Data referenced: `addressDetails`, `businessName`

### 6. Ingredients  `(html7)`
- Data referenced: `IngredientData`, `ingredient`
- Contains inline logic (ternary/map/reduce over data) — port as app logic

### 7. Weight  `(html8)`

### 8. Nutritional information panel  `(html9)`

### 9. Statement and declarations  `(html10)`
- Data referenced: `allergyDeclarations`, `statementsSummary`
- Contains inline logic (ternary/map/reduce over data) — port as app logic

### 10. Date marks  `(html11)`
- Data referenced: `bestDate`, `dateMarkFood`

### 11. Lot identification  `(html12)`
- Data referenced: `batch`, `noDateBatch`
- Contains inline logic (ternary/map/reduce over data) — port as app logic

### 12. Storage conditions and directions for use  `(html13)`
- Data referenced: `directionsForUse`, `storageConditions`
- Contains inline logic (ternary/map/reduce over data) — port as app logic

### 13. Claims  `(html15)`

### 14. Country of origin  `(html14)`

### 15. Health star rating  `(html16)`

### 16. Example food label  `(html4)`
- Data referenced: `IngredientData`, `addressDetails`, `allergyDeclarations`, `batch`, `bestDate`, `businessName`, `dateMarkFood`, `directionsForUse`, `foodName`, `ingredient`, `noDateBatch`, `productDescription`, `statementsSummary`, `storageConditions`
- Contains inline logic (ternary/map/reduce over data) — port as app logic

### 17. Legibility requirements  `(html5)`
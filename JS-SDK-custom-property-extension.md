# Adaptive cards JS SDK custom property extension

## Important locations

- The AdaptiveCards schema is defined in `schemas/<version>`.
- The JS SDK is located in `source/nodejs/adaptivecards/`
- JS SDK Versions `source/nodejs/adaptivecards/src/serialization.ts`.


## Extending AdaptiveCards schema

1. Go to the `schemas/src` folder
2. Change the json schema for the component that needs to be extended

Example `Input.Text.json`

```json
{
	"extends": "Input",
	"properties": {
		"checkDigit": {
			"type": "string",
			"description": "The initial value for this field.",
			"version": "1.3.1"
		}
	}
}
```

4. Go the the `source/nodejs/ac-typed-schema` and generate the json schema for the adaptive cards:

```
npm install
npm run build
npm run generate-adaptive-schema
```
4. The generated schema is located in `schemas/adaptive-card.json`.
5. Create new folder with the schema version `schemas/x.y.z` and copy here the generated `adaptive-card.json` file.

## Extending the Javascript SDK with custom validator

1. Go to the `/source/nodejs/adaptivecards/src` folder.
2. In the `card-elements.ts` you can find the Input components.
3. Find the component that you need to extend and in the `//#region Schema` add the new properties.

Extending TextInput with property checkDigit that is used for intput validation:

```js
export class TextInput extends Input {
    //#region Schema

    . . .
    
    static readonly checkDigitProperty = new StringProperty(Versions.v1_4, "checkDigit");

    @property(TextInput.checkDigitProperty)
    checkDigit?: string;

    //#endregion
    
    . . .
    
    isValid(): boolean {
        if (!this.value) {
            return true;
        }

        if (this.regex) {
            return new RegExp(this.regex, "g").test(this.value);
        }

        if (this.checkDigit) {
            // Check digit logic
        }

        return true;
    }

	. . .
}
```

## Extending designer 

1. To add new component version in designer you have to go to `source/nodejs/adaptivecards-designer/src/shared.ts ` and add the version:

```ts
export var SupportedTargetVersions: Adaptive.Version[] = [
    Adaptive.Versions.v1_0,
    Adaptive.Versions.v1_1,
    Adaptive.Versions.v1_2,
    Adaptive.Versions.v1_3,
    // Added version
    Adaptive.Versions.v1_4,
];
```

2. After that you have to set the default target version in `source/nodejs/adaptivecards-designer/src/card-designer.ts`:

```ts
    . . .
    private _targetVersion: Adaptive.Version = Adaptive.Versions.v1_4;
    . . .
```

## Running the docs

Got to `source/nodejs/` and run the following commands

```
npm install
npx lerna bootstrap

npx lerna run build

cd adaptivecards-site
npx lerna run release
npm start
```

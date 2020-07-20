
While Fake Filler comes with sensible defaults for most common use cases, you can customize the settings for your requirements. The two ways you can customize Fake Filler is through custom fields and profiles (coming soon in the Pro version of the extension).

# Custom Fields

Custom fields determine how Fake Filler will generate dummy data for the input fields it finds on a page.

## How Fake Filler matches custom fields

Fake Filler can use the ID, NAME, CLASS, and PLACEHOLDER values of an input field in addition to the label text to determine its data type. You can determine what the extension will use to match input fields by changing the settings in the General section of the options page. You can adjust the search phrases in the Match field to tweak how Fake Filler determines the correct data type.

Basically, any partial match in the attributes underlined:

> \<label for="match"\>**<u>match</u>**\</label\>  
> \<input type="anything" id="**<u>match</u>**" name="**<u>match</u>**" class="**<u>match</i>**" /\>

When creating custom fields, and deciding what to put in the Match field, please note that:

* The fields are matched based on the order of the custom fields. Therefore, you should order your custom fields so that the most specific ones are at the top while the most generic ones are at the bottom.
* All punctuation is removed before being matched (e.g. user_name will become username). Therefore, if you have `<input type="text" name="user[1].first_name" />` as the input field, the extension will convert the name to `userfirstname`
* Attributes take precedence over any configuration and may override it in some cases, so `<input type="tel" name="first_name" />` will fill in a telephone - not a first name.

The following tables describes the input types and the custom fields you can create to match those types:

| Input Type | Custom Field Types |
|-|-|
| `date` | Date |
| `email` | Email Address |
| `number` | Number |
| `range` | Number |
| `radio` | Randomized List |
| `tel` | Telephone, Regular Expression, Randomized List |
| `text` | *All custom fields* |

For example, consider a field `<input type="tel" name="credit_card_number" />` on your page. You can create a Regular Expression or Randomized List custom field to generate dummy credit card numbers instead of a telephone number. All you need to do is make sure this custom field is ordered above one that is of type Telephone and Number!

# Profiles
Profiles allow you to create different custom fields for different sites. Fake Filler comes with a **Default** profile, which contains some default custom fields. This Default profile cannot be deleted and custom fields within this profile will be used if matching custom fields are not found in other profiles.

Profiles can be created from the Custom Fields page. A profile must have a regular expression that matches the URL of the page that the profile will apply to. When Fake Filler finds a profile that matches the URL of the page on the current tab, the extension icon will have a badge and the tooltip will show the name of the matching profile.

![image](https://user-images.githubusercontent.com/127227/87861153-81f27900-c911-11ea-8443-94f6d609e733.png)

If more than one profile matches the URL of the current tab, then the first one will be used.

Profiles will be available in the Pro version of the extension, which will be launched soon.
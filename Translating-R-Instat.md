By default, the R-Instat user interface displays English language text. The Options dialog allows the user to change to a different language. Currently, the user can select English, French, Portuguese or Swahili. This page describes how to maintain or improve the current translations. It also describes how to add a new language (e.g. Russian).

The R-Instat translations are generated and managed through the CrowdIn translation system. A guide to using CrowdIn can be found [here](https://docs.google.com/document/d/1Dhx_InG9kyUOA4C9iBL-qTWcsN8sQfQwJ7t4mRJyOp4/edit) and a video demonstration can be found [here](https://drive.google.com/file/d/1yoPdxL_Dj2id7uvCZkNrPPyC8SfMNDoL/view?usp=sharing) (Danny Parsons, 30 August 2021). This video has more detail than the document.

## CrowdIn Manager notes

The document and video are aimed at CrowdIn translators. The R-Instat CrowdIn project also has an owner and manager roles.

![image](https://user-images.githubusercontent.com/57253949/183846540-fa70c789-9917-4f1d-9532-addf9256db98.png)

This section contains notes for CrowdIn managers.

TODO


## Technical Notes

This section contains additional technical notes.

### Comments below are taken from Issue #6696, 26 August 2021

> As you discovered, at runtime, R-Instat does not always use the label that you specify in Visual Studio Designer. Instead, R-Instat goes to the translation database, finds the control in the `form_controls` table, and then uses the text in the `form_controls.id_text` column (see below).

>![image](https://user-images.githubusercontent.com/57253949/130978002-653e5417-3394-46f4-9d0f-376260d1ec12.png)

>That is why, at runtime, R-Instat still displays 'Missing Options'.

>The solution is to update the database with the required text. This should happen automatically when I regenerate the database for the next release. If you would like to see/test the changes inside your PR, then you can update the database manually (let me know if you'd like to do this, and I can show you how).

>@Patowhiz  - when we discussed this morning, we considered changing R-Instat so that if the display language is English, then R-Instat should not use the translation database, and just use the text specified in the Visual Studio designer. However I  thought more about this. I think we always have to use the translation database, even when the display language is English. This is because we cannot assume that the control's text is the display text. This is because the control's text is actually used to populate `form_controls.id_text`, which in turn is used as a key in the `translations` table. Normally, the English text works fine as the key but there are occasions when we need to specify context information. For example if we want to translate the English word 'data' to 2 different French words in 2 dialogs, then we need to specify `form_controls.id_text` as 'data1' and 'data2' to allow 2 different French translations. I'm not sure if I explained that clearly, I'm hapy to discuss if needed.

### Notes taken from Rachel Kirk-Gushowaty email, 24 August 2021

>There are definitely some newer terms which were not in the ISI glossary. I have searched online to the best of my ability (Reverso.com is a really useful site for this) and sometimes just opted for what sounds logical. If there were an opportunity to go through some of the remaining questions with a french speaking statistician that would be a great final step. I worked to standardise terms in Crowdin so that we have consistency throughout the program. 

>Something to note for the Swahili team checking is that due to the concise nature of our English, Crowdin frequently assumes our verbs are nouns (e.g: Group Data, it assumes is A Group of Data but we mean To Group the Data). This changes the meaning significantly and is good to have in mind when reviewing


## Resources
- ISI produced translations of statistical terms into 31 languages ([link](https://www.isi-web.org/isi.cbs.nl/glossary/index.htm)). Please see issue #6504 for further details.

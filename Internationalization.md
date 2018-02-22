# Language 
Multiple languages are supported in VL Dashboard through CodeIgniter's language module and are stored in application/language/[languageName]/. 
Currently supported languages are:
* English
* French

## Add Custom Messages
for each custom_VL_lang.php file that exists, add the message as:

`$lang['context_module_element']              ="message"`

context, module, element are lossely defined as of now, but will hopefully be ailed down more as this proceeds. What can you do?

## Add Non-Supported Language
### Add generic messages files
Download the generic message files from https://github.com/bcit-ci/codeigniter3-translations and place them in the application/language/ folder

### Add custom messages file
Copy the custom_VL_lang.php file from application/language/english/ into application/language/[newLanguageName]/
Translate all the custom messages for the new language

### Add language switch
Add `<li><a href="<?php echo base_url();?>langswitch/switchLanguage/[newLanguageName]"><?php echo lang('common_lang_[newLanguageName]');?></a></li>` to the language dropdown in application/modules/template/views/header_view.php
Add common_lang_[newLanguageName] to every custom_VL_lang.php file that exists
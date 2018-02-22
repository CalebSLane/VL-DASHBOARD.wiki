# Language 
Multiple languages are supported in VL Dashboard through CodeIgniter's language module and are stored in application/language/[languageName]/. 
Currently supported languages are:
* English
* French

## Add Non-Supported Language
### Add generic messages files
Download the generic message files from https://github.com/bcit-ci/codeigniter3-translations and place them in the application/language/ folder

### Add custom messages file
Copy the custom_VL_lang.php file from application/language/english/ into application/language/[newLanguageName]/
Translate all the custom messages for the new language

### Add language switch
Add > <li><a href="<?php echo base_url();?>langswitch/switchLanguage/english"><?php echo lang('common_lang_english');?></a></li>
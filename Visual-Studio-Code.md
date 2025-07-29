We are using [Visual Studio Code](https://code.visualstudio.com/download) as the IDE of choice within the Drupal team. This is due to the lack of requirement for licensing, availability to all development environments, integrating with Xdebug, Git and other extensions.  

As per [Drupal documentation](https://www.drupal.org/docs/develop/development-tools/editors-and-ides/configuring-visual-studio-code) for configuration of Visual Studio Code, we are using the following extensions:
- ignore PHP Sniffer & Beautifier mentioned in the Drupal documentation as it conflicts with the Drupal extension we are adding below.
- [Eslint](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint)
- [PHP DocBlocker](https://marketplace.visualstudio.com/items?itemName=neilbrayfield.php-docblocker)
- [PHP Debug](https://marketplace.visualstudio.com/items?itemName=xdebug.php-debug)

We are also using:
- [PHP Intelephense](https://marketplace.visualstudio.com/items?itemName=bmewburn.vscode-intelephense-client)
- [Drupal](https://marketplace.visualstudio.com/items?itemName=Stanislav.vscode-drupal) This performs Drupal coding standards (phpcs, coder) but as Syntax highlighting will conflict with the PHP Sniffer and Beautifier mentioned in the Drupal documentation, we are only going to enable this one. 
- [Drupal Smart Snippets](https://marketplace.visualstudio.com/items?itemName=andrewdavidblum.drupal-smart-snippets)
- [Composer extension](https://marketplace.visualstudio.com/items?itemName=ikappas.composer)
- [Twig Language 2](https://marketplace.visualstudio.com/items?itemName=mblode.twig-language-2)
- [YAML](https://marketplace.visualstudio.com/items?itemName=redhat.vscode-yaml)

Whilst we are still working with Drupal 7 we will also enable the following:
- [Drupal 7 snippets](https://marketplace.visualstudio.com/items?itemName=juniormucciolo.drupal-7-snippets)
- [Drupal 7 hooks snippets](https://marketplace.visualstudio.com/items?itemName=pauloamgomes.drupal7-hooks-snippets)
- [Drupal Syntax Highlighting](https://marketplace.visualstudio.com/items?itemName=marcostazi.VS-code-drupal) 

We also setup up the Editor settings - generally on a workspace setting rather than site by site - which is on the [Drupal documentation page](https://www.drupal.org/docs/develop/development-tools/editors-and-ides/configuring-visual-studio-code).

For the Drupal extension installed above to work, we'll need to install some global composer packages so they're available on all projects rather than requiring them per project. Run this command:

`composer global require squizlabs/php_codesniffer drupal/coder phpstan/phpstan phpstan/extension-installer phpstan/phpstan-deprecation-rules mglaman/phpstan-drupal`

Then, add the following line to your **.zshrc** file (or **.bash_profile** if not using zsh) so you can call the new executables from anywhere via `phpcs` or `phpcbf` or `phpstan` without prefixes:

`export PATH="$(composer config -g home)/vendor/bin:$PATH"`

Restart your terminal app (or the integrated terminal) for the changes to take effect.

Navigate to your VSCode settings, then click the **Open Settings (JSON)** button/icon in the right hand corner of the tab bar. Paste the contents of this file, but make sure to keep any lines connected to Theme or Integrated terminal customisations you may already have: [settings.json](uploads/c6936c40ab8b8f14a01fe51b0348b280/settings.json)

Lastly, restart VSCode for the changes to take effect. Now, if you edit a file and there are errors, they will be fixed on save wherever possible! 

If you want to manually trigger the code sniffer and beautifier and disable the automated trigger on save, you can change the settings.json line `"editor.formatOnSave": true,` to `false` and use `option` + `shift` + `F` to trigger the formatting on demand, or use the command palette (`cmd` + `shift` + `P`) to search for the "format document" action.

To configure xdebug follow the [documentation](https://www.drupal.org/docs/develop/development-tools/editors-and-ides/configuring-visual-studio-code#s-configuring-xdebug).  

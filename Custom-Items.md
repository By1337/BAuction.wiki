Adding Custom Items from [Executable Items](https://www.spigotmc.org/resources/custom-items-plugin-executable-items.77578/)

This will also work for most other plugins
You can add a custom item to both `/ah search` and in the categories
1. Take the custom item in your hand
2. Execute the command `/ah admin parse tags` and look for unusual tags, in our case, this is some tag related to the Executable Items plugin

![image](https://github.com/By1337/BAuction/assets/115788253/96f72437-6f10-4efd-9fbb-fa2931a35836)

3. You will see that the auction detected a tag starting with `executableitems` and by its name, you understand that this is our candidate
4. Copy our custom tag

![image](https://github.com/By1337/BAuction/assets/115788253/2999aad6-b506-4b5b-a139-58f294208cc1)

- Adding to `/ah search`

  Open the `tagUtil.yml` file

  Scroll down to the `translate` section

  And add our tag
```yaml
translate:
  custom_item: executableitems:ei-id:example
```
  Reload the auction and you will see that the tooltip has appeared

![image](https://github.com/By1337/BAuction/assets/115788253/e3024110-4a93-4c4e-befe-350cbd461e50)

- Adding to categories

  Open the `sorting.yml` file

  Find the desired category in the `categories` block

  and add our tag in `tags`

![image](https://github.com/By1337/BAuction/assets/115788253/913460eb-047b-4b63-b60d-b147524f7953)

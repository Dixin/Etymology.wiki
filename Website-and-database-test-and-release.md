# Test environments

- PC
    - 360 browser
    - Baidu browser
    - Chrome
    - Edge
    - Firefox
    - IE 11, IE 10, IE 9
    - Opera
    - QQ browser
    - Sogou browser
    - UC browser
- macOS (Follow these steps to install macOS VM on Windows PC: https://techsviewer.com/install-macos-sierra-vmware-windows)
    - Chrome
    - Firefox
    - Safari
- Ubuntu (Install Ubuntu VM on Windows PC)
    - Chrome
    - Firefox
- Android
    - Chrome
    - Edge
    - Firefox
    - Opera
- iOS
    - Chrome
    - Edge
    - Firefox
    - Opera
    - Safari

All the above browsers should be tested because
- They are different. Event one browser, like Chrome, works differently on different platforms.
- I have very carefully designed, very strict security policies in both database and website code, to prevent data and image theft/crawling, when the browsers are upgraded, they may stop working. For example, 360 browser recently has a new way to handle cookies, which is different from most of the other browsers. This problem was identified in tests, and the code is updated to adapt to the new behavior of 360 browser.

# Test cases

1. ## Verify the web page visibility and adaptability. 
    1. [x] It should be rendered correctly. 
    1. [x] All elements in all sections (intro, search, articles, news, videos, wechat, about, contact, donation, contributors) should be displayed, organized, and aligned.
    1. [x] When resizing the browser, all elements in all sections should adapt to all screen sizes.
1. ## Verify all texts. 
    1. [x] All text should be correct with no typo, and specific.
1. ## Verify all images. 
    1. [x] All images should be correct and up to date, especially the QR codes.
1. ## Verify the navigation.
    1. [x] The navigation bar, logo, navigation menu, navigation items, and search should be displayed correctly.
    1. [x] when resizing the browser, the navigation bar, logo, navigation menu, navigation items, and search should be adaptive to all screen sizes.
    1. [x] The navigation menu and items should be expanded and collapsed correctly.
    1. [x] When clicking each navigation item, the web page should navigate to the correct target with a smooth animation, and the hash in URI should be updated to the correct value (\#home, \#research, \#news, \#videos, \#wechat, \#about, \#contact, \#donation, \#contributors), and the clicked navigation item should be highlighted.
    1. [x] When scroll up and down the web page, the hash in URI should be automatically updated to the correct value (\#home, \#research, \#news, \#videos, \#wechat, \#about, \#contact, \#donation, \#contributors), and the corresponding navigation item should be highlighted.
1. ## Verify the main search.
    1. [x] Initially, the search text box should have the default character `车`. The the web page should display the result for `车`.
    1. [x] The search text box should validate the input. The input must be a single character and must be Chinese character. If not, a proper error message should be displayed.
    1. [x] If the the search text box has valid value, when pressing enter or clicking the search button, it should start the search. The search button should be disabled and not clickable, and display a loading indicator.
    1. [x] When the search is done, the search button should be enabled. If there is any error, a proper error message should be displayed. If not, the search result should be displayed.
    1. [x] when the search is done, the page should scroll down to error message or search result automatically with smooth animation. The hash in URI should be updated to the searched Chinese character, like `\#车` or '\#%E8%BD%A6'.
    1. [x] Change the hash in URI to Chinese character, like `\#人` or `\#%E4%BA%BA`, and press enter, the specified Chinese character should be searched.
1. ## Verify the search result. 
    Use test characters in https://github.com/Dixin/Etymology/issues/83
    1. [x] The etymology result should be correct.
    1. [x] The Unicode hyperlinks should work correctly.
    1. [x] The oracle, bronze, seal, liushutong characters should be displayed correctly with picture and id label.
    1. [x] when resizing the browser, the layout of etymology and all characters should be adaptive to all screen sizes.
1. ## Verify the high quality image dialog.
    1. [x] Clicking the image or id label, a modal dialog should pop up. A large smooth character should be displayed correctly in the dialog.
    1. [x] When resizing the browser, the dialog layout should be adaptive in the page. The large character image should be adaptive in the dialog.
    1. [x] The dialog should be closed When clicking the space outside the dialog, or clicking the close button at the top of the dialog, or clicking the close button at the bottom of the dialog.
    1. [x] When clicking a different character, the dialog should pop up and show the different character.
1. ## Verify the search in the navigation bar.
    1. [x] The text box should have the same search behavior as the main search.
    1. [x] The search button should have the same search behavior as the main search.
    1. [x] The search button should have synchronized status as the main search. when clicking either search button, both search buttons should be disabled and show the loading indicator. When the search is done, both search buttons should be enabled.
    1. [x] The text box should be synchronized with the main search. When clicking either search button, the searched Chinese character should be displayed in both text boxes.
1. ## Verify the random character button. 
    1. [x] When clicking this button, it should pop a character in the main search text box as well as the text box in navigation bar, and display the result. 
    1. [x] The character should be commonly used character. 
    1. [x] The search result should have at least one oracle, at least one bronze, at least one seal, at least one liushutong.
1. ## Verify the hyperlinks. 
    1. [x] All hyperlinks (articles, wechat posts, news, videos, emails) should all work and point to the right target. 
1. ## Verify the articles.
    1. [x] Each article's layout and style should be correct.
    1. [x] Each article should display header and footer correctly. 
    1. [x] Clicking the header should navigate back to home page correctly.
    1. [x] When resizing the browser, the article should be adaptive to all screen sizes.
    1. [x] The article URI should be consistent with the the article title texts, e.g. `why-study-chinese-etymology`.

# Release steps

1. Review GitHub issues, make sure all issues relevant to the release are closed properly.
1. Take a snapshot of `development` database, deploy as `staging`.
1. Deploy code to `staging` website, connected with `staging` database.
1. Test `staging` website with **Chrome**, using the above test cases.
1. Repeat the tests in 360 browser, Baidu browser, Edge, Firefox, IE 11, IE 10, IE 9, Opera, QQ browser, Safari, Sogou browser, UC browser.
1. If there is any issue, fix the issue, and repeat from step 1. If everything is good, swap (`staging` website + `staging` database) with (`production` website + `production` database).
1. Delete previous `production` website, delete previous `production` database. They will keep generating charges if not deleted. 
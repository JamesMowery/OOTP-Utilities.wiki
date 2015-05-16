If you haven't already, please read the **OOTP Utilities Visual Installation Guide** before using: https://github.com/JamesMowery/OOTP-Utilities/wiki/OOTP-Utilities-Visual-Install-Guide

[![Salary Screen](https://raw.githubusercontent.com/JamesMowery/OOTP-Utilities/master/docs/img/01.png)](https://raw.githubusercontent.com/JamesMowery/OOTP-Utilities/master/docs/img/01.png)

Navigate to the salaries screen by going to Your Team > Front Office > Salaries. Then click the red "Open In External Browser" on the top right.

[![HTML Salary Screen View](https://raw.githubusercontent.com/JamesMowery/OOTP-Utilities/master/docs/img/02.png)](https://raw.githubusercontent.com/JamesMowery/OOTP-Utilities/master/docs/img/02.png)

You should now see your salary information in a browser window. If not, re-visit step one.

[![HTML Copy](https://raw.githubusercontent.com/JamesMowery/OOTP-Utilities/master/docs/img/03.png)](https://raw.githubusercontent.com/JamesMowery/OOTP-Utilities/master/docs/img/03.png)

Copy from the top-left "Name" header to the very last, bottom-right salary, as indicated in the image.

[![Paste Into Google Spreadsheet](https://raw.githubusercontent.com/JamesMowery/OOTP-Utilities/master/docs/img/04.png)](https://raw.githubusercontent.com/JamesMowery/OOTP-Utilities/master/docs/img/04.png)

Paste this information into the very top-left cell of a new Google Sheet (formally Google Spreadsheets).

[![Menu Interface](https://raw.githubusercontent.com/JamesMowery/OOTP-Utilities/master/docs/img/05.png)](https://raw.githubusercontent.com/JamesMowery/OOTP-Utilities/master/docs/img/05.png)

Here's quick overview of the options:

* **Format Data & Compute Totals** — A helper function that performs a data format and computes the salary totals, projected budgets, and remaining salary room. It's an **all-in-one function**. Select the (With Color) option to apply colors before formatting the data.
* **Format Data Only** — Clears out extraneous data from the cells, and allows the salaries to be properly rendered as full numbers (for easier modification). Generally, you will **do this first**. This option does the formatting, without computing totals.
* **Compute All Totals** — A helper function that computes salary totals, projected budgets, and remaining salary room all in one.
* **Compute Salary Totals** — A function that creates a "TOTAL" field and adds a SUM formula to add up the total cost of all your salaries per each year.
* **Compute Budget Estimates** — A function that allows you to enter in your past, present, and future budgets to project your future budgets for the next 7 years (by using the Google TREND formula).
* **Compute Remaining Budget** — Inserts a MINUS formula, subtracting your salary totals from your budget to give you an idea of how much remaining budget/salary you have to work with.
* **Add/Update Cell Coloring** — Applies color to your cells. **Important:** You must do this before formatting your data, since this uses the salary parenthetical — (auto), (A), (P), (T), etc. — to color the cells. Formatting removes this data to turn the cells into usable numbers.
* **Remove Cell Coloring** — Removes the background colors **only** from the cells that contain salary data.
* **Add/Reset Settings Sheet** — Creates a "settings" sheet, which can be located on the tabs on the bottom of the spreadsheet, that enables you to customize some of the functions of the spreadsheet.

[![Color Options](https://raw.githubusercontent.com/JamesMowery/OOTP-Utilities/master/docs/img/06.png)](https://raw.githubusercontent.com/JamesMowery/OOTP-Utilities/master/docs/img/06.png)

Select these options to apply coloring to your data before you format it.

[![Format With Color](https://raw.githubusercontent.com/JamesMowery/OOTP-Utilities/master/docs/img/07.png)](https://raw.githubusercontent.com/JamesMowery/OOTP-Utilities/master/docs/img/07.png)

Select these options to apply coloring to your data while you format it.

[![Compute Salaries](https://raw.githubusercontent.com/JamesMowery/OOTP-Utilities/master/docs/img/08.png)](https://raw.githubusercontent.com/JamesMowery/OOTP-Utilities/master/docs/img/08.png)

Select these options to compute your salary totals.

[![Compute Budgets](https://raw.githubusercontent.com/JamesMowery/OOTP-Utilities/master/docs/img/09.png)](https://raw.githubusercontent.com/JamesMowery/OOTP-Utilities/master/docs/img/09.png)

Select these options to compute your projected budgets. When you select this, four prompts will come up asking you to enter in your salary information. View the next few steps to see how this works in detail.

[![Compute Budgets Popup](https://raw.githubusercontent.com/JamesMowery/OOTP-Utilities/master/docs/img/10.png)](https://raw.githubusercontent.com/JamesMowery/OOTP-Utilities/master/docs/img/10.png)

This is the prompt you will see when computing your projected budgets. View the next image to see where to locate this data.

[![Financial View](https://raw.githubusercontent.com/JamesMowery/OOTP-Utilities/master/docs/img/11.png)](https://raw.githubusercontent.com/JamesMowery/OOTP-Utilities/master/docs/img/11.png)

The financial view is where you can locate your past, present, next and next two years of budget information.

[![Financial data Locations](https://raw.githubusercontent.com/JamesMowery/OOTP-Utilities/master/docs/img/12.png)](https://raw.githubusercontent.com/JamesMowery/OOTP-Utilities/master/docs/img/12.png)

More in-depth view of which data correlates to which prompt. Simply navigate to the Financials page, and enter the data as shown for your own team. The "BUDGET" row will then be populated with the data you entered, along with filling in the future years by utilizing the Google TREND formula.

[![Remaining Budget](https://raw.githubusercontent.com/JamesMowery/OOTP-Utilities/master/docs/img/13.png)](https://raw.githubusercontent.com/JamesMowery/OOTP-Utilities/master/docs/img/13.png)

This function calculates the remaining budget/salary room you have available for each year.

[![Settings Sheet](https://raw.githubusercontent.com/JamesMowery/OOTP-Utilities/master/docs/img/14.png)](https://raw.githubusercontent.com/JamesMowery/OOTP-Utilities/master/docs/img/14.png)

The settings sheet can be used to modify how the spreadsheet works.

* **Freeze First Row/Column** — Enables you to apply a freeze to the first row and column. It makes the spreadsheet slightly more visually distinctive, and also allows you to always view the player name and year regardless of where you scroll on the spreadsheet.
* **Color Options** — This allows you to customize the background color that is applied when using the "Add/With Color" options. If you have already applied color to your cells, and then modify these options, be sure to use the "Add/Update Cell Coloring" option in the menu to apply the new colors. **Important**: You must do this before formatting your data.
* **Number Format** — This affects how the numbers are represented. You can tweak this to your own personal preference. I'd recommend reading the link within the spreadsheet for more information. But I imagine you'd probably find this most useful if you're using a different currency.
* **Row Text** — This modifies what is written in the first cell of each row for the computed salary TOTAL, the BUDGET, and the REMAINING salary/budget room. You can modify these, but the default is probably good for most people.

[![All The Possibilities](https://raw.githubusercontent.com/JamesMowery/OOTP-Utilities/master/docs/img/15.png)](https://raw.githubusercontent.com/JamesMowery/OOTP-Utilities/master/docs/img/15.png)

You can now enter in your own projected salaries for your individual players, and view the impacts of these decisions. Feel free to tweak the numbers, apply your own formatting. You will now always have a more in-depth view of how your financial decisions right now and in the future will impact your club for nearly the next decade.
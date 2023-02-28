Due to [limited HTML support inside Azure](https://learn.microsoft.com/en-us/azure/devops/project/wiki/wiki-markdown-guidance?view=azure-devops#html-tag-support-in-wiki-pages), you need to inject JavaScript to make the table interactive.
![video of how to sort and filter the table](https://user-images.githubusercontent.com/1689033/221364567-c5ca0a3d-9e00-4730-b33e-052cfc1aa521.gif)

1. Add a [JavaScript bookmarklet](https://gist.github.com/caseywatts/c0cec1f89ccdb8b469b1#try-one-out) with the code below.  
2. Run it after the wiki page has loaded.  
3. To sort: Click check headers
4. To filter: Click the hamburger menu on check headers and use the checkboxes

```js
{
    const DESC = "DESC";
    const ASC = "ASC";
    let filterContainer = null;

    const stripArrows = (text) => {
        return text.replace(/( ↓| ↑|☰| ?)/g, "");
    };

    const table = document.querySelector("table#service-scorecard");
    const storage = (() => {
        const findHeaderRow = () => {
            return Array.from(table.querySelectorAll("tr")).find(row => {
                return Array.from(row.querySelectorAll("td, th")).every(cell => cell.colSpan == 1);
            });
        };
        const headerRow = findHeaderRow(table);
        const rowsBeforeHeaderRow = Array.from(table.querySelectorAll("tr")).filter(row => Array.prototype.indexOf.call(row.parentNode.children, row) < Array.prototype.indexOf.call(row.parentNode.children, headerRow));
        const rowsAfterHeaderRow = Array.from(table.querySelectorAll("tr")).filter(row => Array.prototype.indexOf.call(row.parentNode.children, row) > Array.prototype.indexOf.call(row.parentNode.children, headerRow));
        const filters = Array.from(headerRow.querySelectorAll("td, th")).reduce((acc, cell) => {
            const orderBy = stripArrows(cell.textContent);
            const values = Array.from(new Set(Array.from(rowsAfterHeaderRow).map(row => row.querySelectorAll("td, th").item(Array.from(headerRow.querySelectorAll("td, th")).findIndex(cell => cell.textContent == orderBy)).textContent)));
            acc[cell.textContent] = values;
            return acc;
        }, {});

        return { 
            rowsBeforeHeaderRow, 
            headerRow, 
            rowsAfterHeaderRow, 
            filters,
            order: DESC,
            orderBy: "Average"
        };
    })();

    const cloneElement = (element) => {
        const clone = element.cloneNode(true);
        return clone;
    };

    const order = (orderByColumnIndex, order) => {
        return (rowA, rowB) => {
            if (rowA.querySelectorAll("td, th").item(orderByColumnIndex).textContent == "n/a") return order == DESC ? 1 : -1;
            if (rowB.querySelectorAll("td, th").item(orderByColumnIndex).textContent == "n/a") return order == DESC ? -1 : 1;

            const rowAContentAsInteger = parseInt(rowA.querySelectorAll("td, th").item(orderByColumnIndex).textContent);
            const rowBContentAsInteger = parseInt(rowB.querySelectorAll("td, th").item(orderByColumnIndex).textContent);
            if (isNaN(rowAContentAsInteger) || isNaN(rowBContentAsInteger)) {
                const rowAContentAsString = rowA.querySelectorAll("td, th").item(orderByColumnIndex).textContent;
                const rowBContentAsString = rowB.querySelectorAll("td, th").item(orderByColumnIndex).textContent;
                if (rowAContentAsString > rowBContentAsString) return order == DESC ? -1 : 1;
                if (rowAContentAsString < rowBContentAsString) return order == DESC ? 1 : -1;
                return 0;
            }
            if (rowAContentAsInteger > rowBContentAsInteger) return order == DESC ? -1 : 1;
            if (rowAContentAsInteger < rowBContentAsInteger) return order == DESC ? 1 : -1;
            return 0;
        }
    };

    const matchesFilter = (row) => {
        return Object.entries(storage.filters).every(([orderBy, allowedValues]) => {
            const cell = row.querySelectorAll("td, th").item(Array.from(storage.headerRow.querySelectorAll("td, th")).findIndex(cell => cell.textContent == orderBy));
            return allowedValues.includes(cell.textContent);
        });
    };

    const addClickHandler = (headerRow) => {
        const cells = Array.from(headerRow.querySelectorAll("td, th"));
        cells.forEach(cell => {
            cell.addEventListener("click", (event) => {
                const column = cell;
                const columnIndex = Array.from(column.parentNode.children).indexOf(column);
                const orderBy = stripArrows(column.textContent);
                const order = storage.orderBy == orderBy && storage.order == DESC ? ASC : DESC;
                storage.orderBy = orderBy;
                storage.orderByColumnIndex = columnIndex;
                storage.order = order;
                fromStorage();
            });
        });
        cells.forEach(cell => cell.style.cursor = "pointer");
        cells.forEach(cell => {
            const orderBy = cell.textContent;
            const filterButton = document.createElement("span");
            filterButton.textContent = "☰";
            filterButton.style.position = "absolute";
            filterButton.style.top = "0";
            filterButton.style.left = "0";
            filterButton.style.zIndex = "2";
            filterButton.addEventListener("click", (event) => {
                if (filterContainer) {
                    filterContainer.remove();
                    filterContainer = null;
                }

                const values = Array.from(new Set(Array.from(storage.rowsAfterHeaderRow).map(row => row.querySelectorAll("td, th").item(Array.from(storage.headerRow.querySelectorAll("td, th")).findIndex(cell => cell.textContent == orderBy)).textContent))).sort((a, b) => {
                    const aAsInteger = parseInt(a);
                    const bAsInteger = parseInt(b);
                    if (isNaN(aAsInteger) || isNaN(bAsInteger)) {
                        if (a > b) return 1;
                        if (a < b) return -1;
                        return 0;
                    }
                    return bAsInteger - aAsInteger;
                });

                const checkboxes = values.map(value => {
                    const checkbox = document.createElement("input");
                    checkbox.type = "checkbox";
                    checkbox.name = value;
                    checkbox.dataset.tableFilter = orderBy;
                    checkbox.checked = storage.filters[orderBy] && storage.filters[orderBy].includes(value);
                    checkbox.addEventListener("change", (event) => {
                        storage.filters[orderBy] = Array.from(document.querySelectorAll(`input[data-table-filter="${orderBy}"]`)).filter(checkbox => checkbox.checked).map(checkbox => checkbox.name);
                        fromStorage();
                    });
                    const label = document.createElement("label");
                    label.appendChild(checkbox);
                    label.appendChild(document.createTextNode(stripArrows(value)));
                    return label;
                });
                
                filterContainer = document.createElement("div");
                filterContainer.style.position = "fixed";
                filterContainer.style.top = "10em";
                filterContainer.style.right = "5em";
                filterContainer.style.display = "flex";
                filterContainer.style.flexDirection = "column";
                filterContainer.style.lineHeight = "2rem";
                filterContainer.style.backgroundColor = "var(--background-color,rgba(255, 255, 255, 1))";
                filterContainer.style.padding = "1em";
                filterContainer.style.zIndex = "100";

                const closeButton = document.createElement("button");
                closeButton.className = "wh-edit-btn bolt-button enabled bolt-focus-treatment";
                closeButton.textContent = "Close";
                closeButton.addEventListener("click", (event) => {
                    filterContainer.remove();
                    fromStorage();
                    console.log({ storage });
                });
                filterContainer.appendChild(closeButton);
                checkboxes.forEach(checkbox => filterContainer.appendChild(checkbox));
                document.body.appendChild(filterContainer);
                event.stopPropagation();
                event.preventDefault();
                return false;
            });
            cell.appendChild(filterButton);

            if (storage.orderBy == orderBy) {
                const arrow = document.createElement("span");
                arrow.style.position = "absolute";
                arrow.style.top = "0";
                arrow.style.right = "0";
                arrow.textContent = storage.order == DESC ? " ↓" : " ↑";
                cell.appendChild(arrow);
            }
        });

        return headerRow;
    };

    const makeChildrenRelativePosition = (element) => {
        Array.from(element.children).forEach(child => {
            child.style.position = "relative";
        });
        return element;
    };

    const makeSticky = (element) => {
        Array.from(element.querySelectorAll("td, th")).forEach(cell => {
            cell.style.position = "sticky";
            cell.style.zIndex = "1";
            cell.style.top = Array.from(cell.parentNode.children).filter(child => Array.prototype.indexOf.call(child.parentNode.children, child) < Array.prototype.indexOf.call(child.parentNode.children, cell)).reduce((acc, child) => acc + child.offsetHeight, 0) + "px";
        });
        return element;
    };

    const fromStorage = () => {
        table.innerHTML = "";
        table.style.position = "relative";
        storage.rowsBeforeHeaderRow.forEach(row => makeSticky(makeChildrenRelativePosition(cloneElement(table.appendChild(row)))));
        table.appendChild(addClickHandler(makeSticky(makeChildrenRelativePosition(cloneElement(storage.headerRow)))));
        const orderByColumnIndex = Array.from(storage.headerRow.querySelectorAll("td, th")).findIndex(cell => cell.textContent == storage.orderBy);
        storage.rowsAfterHeaderRow.filter(matchesFilter).sort(order(orderByColumnIndex, storage.order)).forEach(row => cloneElement(table.appendChild(row)));
    };

    fromStorage();
}
```
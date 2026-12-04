Before marking an item tested one should
1. Test using desktop and mobile
2. Test all languages
3. Test as logged in user and not-logged in user (where appropriate)


- [ ] Navbar
  - [ ] Login
    - [ ] Press login button, log in, and see your name in navbar
    - [ ] Go to vieraslajit-dev.laji.fi/ilmoita and check that your Vieraslajit observations are shown (if any)
    - [ ] Press logout button and check that your Vieraslajit observations are hidden
  - [ ] Language
    - [ ] Click FI / SV / EN and check that the page content is translated accordingly
  - [ ] Finland & EU lists
    - [ ] Press "Invasive alien species in Finland" button and check that it links to taxon search with "National list" filter prefilled
    - [ ] Press "Invasive alien species in EU" button and check that it links to taxon search with "EU list" filter prefilled
  - [ ] Autocomplete search
    - [ ] Type query (example: "jätti") and see a list of results ("jättipalsami", "jättipoimu", "jättituija"..)
    - [ ] See details of the first result including taxon group icon (example: leaf), vernacular name, scientific name and observation count
    - [ ] Clicking vernacular name or scientific name links to taxon page
    - [ ] Clicking observation count links to observation map and prefills the taxon name to filters
- [ ] Home
  - [ ] Check that "Report observation" links to report observation page
  - [ ] Check that latest news are shown and clicking a news title opens it
  - [ ] Check that "Keep an eye on" taxa and their images are shown and that clicking opens their taxon page
- [ ] Taxon search
  - [ ] "Invasive alien species" tab opens taxon search
  - [ ] Filters
    - [ ] Test each filter separately and check that they give results and that they reduce the number of results
    - [ ] Select "National list" and check result count and also select "EU list" and see the number of results increase (union)
    - [ ] Select "National list" first and then select "Plants" and see the number of results decrease (intersection)
    - [ ] Select "Plants" first and then select "Mammals and birds" and see the number of results increase (union)
  - [ ] Sorting
    - [ ] Test each sort order and see that "English name" and "Scientific name" orders names starting with "A" or empty first
  - [ ] Results
    - [ ] Check that number of results is shown
    - [ ] Check that results have an image (or vieraslajit-logo), vernacular name and scientific name
    - [ ] Select "National list" filter and check that results also show the name of the list under name
  - [ ] List
    - [ ] Press "List" and check that table shows results
    - [ ] Test sorting the list by clicking column titles
    - [ ] Check that "Establishment" column shows values (example: "Established") instead of keys (example: "MX.invasiveEstablished")
    - [ ] Apply filters "National list" and "Plants" and press "Export" and compare the downloaded Excel file to list results
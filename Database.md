
# Scraping and Data Mining

First of all, we obtained a zip file from the Texas ethics commission with a series of CSV files that contained individual contribution data structured as : [fill in columns]
As well as a list of filers to the Texas ethics commission which comprised of politicians and PACs ( Political Action Committees )










Since there exists quite literally hundreds of thousands of data points (of albums, artists, and tracks), it would have been impractical to scrape all of the possible data that Spotify's Web API could return. Instead, SweetMusic's database contains a certain number of rows per table.

Since each table has a one-to-many or many-to-many relationship with each other, each row of a table links to one or more rows, of one or more tables. Each Artist has a "top Track" and a "most recently released Album". Each album has multiple Tracks, and each of those Tracks have one or more Artists, which in turn each have a "top Track" and a "most recently release Album", etc. This posed a problem - when first running scraper.py, the script would take an extremely long time to run (so long, that it was more practical to just kill the process). So, the scraper simply just stops scraping data when it hits a certain number of Artists/Albums/Tracks.

To actually scrape the data, scraper.py begins by being passed a few Spotify Artist unique IDs. All of these IDs are added to a queue of Artists. Then, as the scraper goes through the Artists queue, for each of those Artists, the "top Track" ID and "most recent Album" ID are added to separate queues. The scraper then goes through both of those queues after the Artists queue is empty, queueing up IDs in their respective queues. The scraper currently cuts off at 350 Tracks, or 250 Albums, or 200 Artists.
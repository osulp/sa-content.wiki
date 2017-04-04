# Getting Set Up
**For New Users/Managers:**
* create an ssh key (see: https://www.drupal.org/node/1070130)
* create with no passphrase
* send ssh key to server admin (josh gum for now)

# Login to the Server
**Login to Torrent Server:**
* `ssh bt@lib-bt.library.oregonstate.edu`
* if this doesn't automatically login to the server, contact admin (ETS Developers)

# To Load New Content to the Torrent Server:

**Copy file to server:**
* go to directory of the file you wish to copy to the server
* `scp example.txt bt@lib-bt.library.oregonstate.edu:/preserve1/transmission/data/`
* if you are copying a directory, use `scp -r exampleDirectory bt@lib-bt.library.oregonstate.edu:/preserve1/transmission/data/`


**Generate a .torrent file:**
*  on the logged in server: `transmission-create --private -o "/preserve1/transmission/torrents/example.torrent" -c "Example comment here" -t "http://lib-bt.library.oregonstate.edu:80/announce.php" "/preserve1/transmission/data/example.txt"`

 
**Register the .torrent file with the torrent tracker (once the torrent file has been created):**
* `transmission-remote -n 'transmission:transmission' -a /preserve1/transmission/torrents/example.torrent`

**Load .torrent file to ScholarsArchive@OSU:**
* download torrent file: `scp bt@lib-bt.library.oregonstate.edu:/preserve1/transmission/torrents/example.torrent ~/Downloads`
* load the file from ~/Downloads to ScholarsArchive@OSU

**Naming and Metadata Conventions:**
* the readme.txt file should be loaded alongside the torrent file and should also be packaged with the dataset that is being torrented
* torrent file names should be the last name of the first author and the unique identifier for the repository item (e.g. smith_60849.torrent)
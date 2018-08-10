## Tests

Run in docker-compose in a TYPO3 instance with

`docker-compose exec -T web vendor/bin/phpunit --colors=always -c web/typo3conf/ext/bib/.Build/UnitTests.xml web/typo3conf/ext/bib/Tests`

or without docker compose:

`vendor/bin/phpunit --colors=always -c web/typo3conf/ext/bib/.Build/UnitTests.xml web/typo3conf/ext/bib/Tests`
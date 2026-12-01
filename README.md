# christiancable.co.uk


My personal site.
A quick and dirty port of my old static site using Jekyll and SASS.

## Run it locally

With Docker running (`colima start` if it isn't):

    docker compose up -d

The first start installs the gems, which takes a few minutes. Then the site is at
http://localhost:4000/ and rebuilds itself when a file changes.
`docker compose logs -f` shows the build; `docker compose down` stops it.

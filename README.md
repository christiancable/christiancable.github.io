# christiancable.co.uk


My personal site.
A quick and dirty port of my old static site using Jekyll and SASS.

## Run it locally

With Docker running (`colima start` if it isn't):

    docker compose up -d

The first start installs the gems, which takes a few minutes. Then the site is at
http://localhost:4000/. With Colima, Docker doesn't pass file changes into the
container, so the site doesn't rebuild on its own: `docker compose restart` after an edit.
`docker compose logs -f` shows the build; `docker compose down` stops it.

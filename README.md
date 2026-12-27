# recept-app

A static page for writing down recipes on a phone or a computer. It saves each recipe as a Markdown file
in a separate private repository through the GitHub API. This repository never contains recipes or keys.

Each device is connected once with a fine-grained token that has read and write access to
"Contents" in the recipe repository only. The token is kept in that browser.

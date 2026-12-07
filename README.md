# xaiid-project.github.io

Website of the [xaiid-project](https://github.com/xaiid-project) organization, published at <https://xaiid-project.github.io/>.

The home page is `index.html`, with an EN/PT language switch. Brand marks, images and partner logos live in `assets/`. The visual identity source is the Figma file "XAIID · Identidade visual".

Each initiative has a folder named after its repository, such as `trap-iot/`. The pages workflow in that repository builds the pages and pushes them to the folder with a deploy key. Do not edit these folders by hand, because the next deploy overwrites them.

To add an initiative, create its card in `index.html` and copy the `pages.yml` workflow from `xaiid-project/trap-iot`, changing the target folder name.

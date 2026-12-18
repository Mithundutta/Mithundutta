# Personal website

The personal website of Mithun Dutta. The site is at https://mithundutta.github.io/Mithundutta/. GitHub builds it automatically, so there is nothing to install.

## How to change something

1. Open the `_data` folder and choose the file from the table.
2. Select the pencil (**Edit this file**), change the text and select **Commit changes**.
3. The site updates in one or two minutes.

| What you want to change | File |
| --- | --- |
| Name, About me, headline numbers, email, links | `_data/profile.yml` |
| Education | `_data/education.yml` |
| Grants, amounts and awards | `_data/grants.yml` |
| Jobs and responsibilities | `_data/experience.yml` |
| Research projects | `_data/projects.yml` |
| Publications | `_data/publications.yml` |
| Skills and training | `_data/skills.yml` |
| Maps | picture in `assets/maps`, then a line in `_data/maps.yml` |
| Photos | picture in `assets/photos`, then a line in `_data/photos.yml` |
| MET Club and your contributions | `_data/metclub.yml` |
| Research interests | `_data/interests.yml` |
| CV | upload a new `assets/cv/Mithun_Dutta_CV.pdf` with the same name |
| Main photo | upload a new `assets/portrait.jpg` with the same name |
| Colours | the `:root` line in `assets/style.css` |

## Two rules for the `_data` files

- Keep the spaces at the start of each line as they are. To add an item, copy an existing one and change the words.
- If a text contains a colon followed by a space, put it in quotes: `title: "Heatwaves: The Silent Killer"`.

If something is typed wrongly, GitHub keeps the last working version online and shows a red cross next to the commit. Fix the line, or open the file's **History** to go back.

Font: Source Serif 4, SIL Open Font License.

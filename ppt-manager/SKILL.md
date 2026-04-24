name: ppt-manager
description: A skill to create, manage, and read PowerPoint presentations using Python and the python-pptx library.
tools:
  - shell
instructions: |
  # PPT Manager Skill

  This skill allows you to interact with PowerPoint (.pptx) files.

  ## Prerequisites

  You need to have the `python-pptx` library installed in your environment.
  If not, you can install it using the provided `requirements.txt`:
  ```bash
  pip install -r skills/ppt-manager/src/requirements.txt
  ```

  ## Skill Structure

  The core Python files are located in the `src` subdirectory of this skill:
  - `src/create_ppt.py`: Contains the `write_ppt_styled` function for creating styled presentations.
    It now accepts arguments for title, output filename, and a JSON content file.
  - `src/ppt_utils.py`: Contains the `read_ppt` function for reading presentation content.
    This file has been modified to accept a `--read` command-line argument for easy usage.
  - `src/example_slides.json`: An example JSON file demonstrating the structure for slide content.

  ## How to Use

  ### 1. Create a Styled Presentation (using `src/create_ppt.py`)

  The `src/create_ppt.py` script now dynamically creates presentations based on provided arguments.

  To create a new presentation:

  1.  **Prepare your slide content** in a JSON file. The format should be a list of dictionaries, where each dictionary represents a slide with a `title` and `text` (which can be a string or a list of strings for bullet points).
      You can refer to `skills/ppt-manager/src/example_slides.json` for the expected format.

  2.  **Execute the `src/create_ppt.py` script** with the following parameters:
      -   `--title`: The main title for your presentation.
      -   `--output`: The desired filename for the output .pptx file.
      -   `--content`: The path to your JSON file containing the slide content.

      Example:
      ```bash
      python skills/ppt-manager/src/create_ppt.py \
        --title "My Custom Presentation" \
        --output "my_custom_presentation.pptx" \
        --content "skills/ppt-manager/src/example_slides.json"
      ```
      This will generate the .pptx file in the current working directory of the agent.

  ### 2. Read a Presentation (using `src/ppt_utils.py`)

  To read the content of an existing PowerPoint file and print its title and main text content to the console:

  1.  **Execute the `src/ppt_utils.py` script** with the `--read` argument, providing the path to the .pptx file you wish to read:
      ```bash
      python skills/ppt-manager/src/ppt_utils.py --read "path/to/your_presentation.pptx"
      ```
      For example, to read the presentation you just created:
      ```bash
      python skills/ppt-manager/src/ppt_utils.py --read "my_custom_presentation.pptx"
      ```
      The content will be printed to your terminal.

  ### Example Workflow:

  1.  **Install dependencies:**
      ```bash
      pip install -r skills/ppt-manager/src/requirements.txt
      ```
  2.  **Create a new presentation using the modified `create_ppt.py`:**
      (Assuming `skills/ppt-manager/src/example_slides.json` exists for content)
      ```bash
      python skills/ppt-manager/src/create_ppt.py \
        --title "Project Update" \
        --output "project_update.pptx" \
        --content "skills/ppt-manager/src/example_slides.json"
      ```
  3.  **Read the newly created presentation:**
      ```bash
      python skills/ppt-manager/src/ppt_utils.py --read "project_update.pptx"
      ```

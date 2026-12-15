# SplitString

[简体中文](README.md) · English

## About

Split a prompt sheet at blank lines and send the first twelve paragraphs to separate string outputs.

**Features**

- Paragraph splitting on blank lines
- Up to 12 independent `STRING` outputs in source order

<a name="catalog"></a>

[View parameters and wiring diagram](#ports)

## Examples

<details>
<summary>Split shot prompts by paragraph</summary>

1. Write a prompt for each shot.
2. Leave one blank line between prompts.
3. Split at consecutive newlines.
4. Connect each paragraph to an encoder.

Nodes · [Split String](#node-1)

![Split shot prompts by paragraph (Chinese diagram)](docs-cn/art/workflow.svg)

![Split String wiring diagram](docs-cn/art/node-001.svg)

</details>

<details>
<summary>Extract the middle paragraph</summary>

Split three paragraphs at blank lines and read the second output.

Example node · [Split String](#node-1)

![Extract the middle paragraph](docs-cn/art/node-001.svg)

</details>

<details>
<summary>Split multiline text into separate outputs</summary>

![Split multiline text into separate outputs](assets/screenshot.png)

</details>

## ComfyUI workflow

[Extract the middle paragraph · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/094-paragraph-split.json)

The preview should contain `willow`.

<a name="install"></a>

## Installation

Install [ComfyUI](https://github.com/Comfy-Org/ComfyUI) and `comfy-cli`, then configure the CLI to use the registry that hosts this version.

```bash
comfy node install comfyui-splitstring-offline@1.0.5 --mode local --no-deps --exit-on-fail
```

`--no-deps` skips dependency installation. The package uses the libraries in the image and the bundle. Restart ComfyUI, double-click the canvas and search for `Split String`.

Reference environment · Linux x86_64 · Python 3.12 · ComfyUI 0.48.1

<a name="ports"></a>

## Parameters and wiring

<a name="node-1"></a>

<details>
<summary>Split String</summary>

Workflow ID `Split String` · Menu `sd`

![Split String · wiring diagram](docs-cn/art/node-001.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `string` | `STRING` | Text |
| Output 1 | `STRING` | `STRING` | Text |
| Output 2 | `STRING` | `STRING` | Text |
| Output 3 | `STRING` | `STRING` | Text |
| Output 4 | `STRING` | `STRING` | Text |
| Output 5 | `STRING` | `STRING` | Text |
| Output 6 | `STRING` | `STRING` | Text |
| Output 7 | `STRING` | `STRING` | Text |
| Output 8 | `STRING` | `STRING` | Text |
| Output 9 | `STRING` | `STRING` | Text |
| Output 10 | `STRING` | `STRING` | Text |
| Output 11 | `STRING` | `STRING` | Text |
| Output 12 | `STRING` | `STRING` | Text |

</details>

---

[Packaging](PACKAGING.md) · [License](LICENSE) · [Original documentation](README.md#original)

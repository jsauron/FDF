# FDF

Wireframe 3D renderer written in **C** with **MiniLibX**: it reads a height map and draws it as an interactive 3D mesh.
First project of the graphics branch at 42 School.

## Features

- Parses `.fdf` height maps (with optional colors)
- Wireframe rendering with projection matrices
- Move, zoom and rotate the model in real time
- Color mode toggle

## Installation

```sh
git clone https://github.com/jsauron/FDF.git
cd FDF
make
```

## Usage

```sh
./fdf map/42.fdf
```

Around 25 sample maps are included in `map/` (`42.fdf`, `mars.fdf`, `pyramide.fdf`, `julia.fdf`…).

## Controls

| Key | Action |
|---|---|
| Arrow keys | Move |
| `+` / `-` | Zoom |
| `x` `y` `z` | Rotate around each axis |
| `Shift` | Change colors |

## Screenshots

![42](https://i.imgur.com/l7J7jC6.png)
![FDF 2](https://i.imgur.com/sJGdswk.png)
![FDF 3](https://i.imgur.com/DSnF2AK.png)
![FDF 4](https://i.imgur.com/2riyvyl.png)
![FDF 5](https://i.imgur.com/9NiR1lX.png)

## License

[MIT](LICENSE)

<p align="center"><a href="https://github.com/jsauron">Made with 🤍 by Jeanne Sauron</a></p>

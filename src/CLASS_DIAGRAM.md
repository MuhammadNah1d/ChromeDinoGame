# Chrome Dinosaur — Class Diagram

```mermaid
classDiagram
    class App {
        +main(String[] args) void
    }

    class ChromeDinosaur {
        -int boardWidth
        -int boardHeight
        -int groundY
        -int dinosaurX
        -int dinosaurY
        -int cactusX
        -int cactusY
        -double velocityX
        -int velocityY
        -int gravity
        -int score
        -int frameCount
        -boolean gameOver
        -Block dinosaur
        -ArrayList~Block~ cactusArray
        -Timer gameLoop
        -Timer placeCactusTimer
        +placeCactus() void
        +paintComponent(Graphics g) void
        +move() void
        +actionPerformed(ActionEvent e) void
        +keyPressed(KeyEvent e) void
        +keyTyped(KeyEvent e) void
        +keyReleased(KeyEvent e) void
    }

    class Block {
        -int x
        -int y
        -int width
        -int height
        -Image img
        -int hitInsetX
        -int hitInsetY
        +hitbox() Rectangle
    }

    class JPanel {
        <<Swing>>
    }

    class ActionListener {
        <<interface>>
        +actionPerformed(ActionEvent e) void
    }

    class KeyListener {
        <<interface>>
        +keyPressed(KeyEvent e) void
        +keyTyped(KeyEvent e) void
        +keyReleased(KeyEvent e) void
    }

    App ..> ChromeDinosaur : creates
    ChromeDinosaur --|> JPanel : extends
    ChromeDinosaur ..|> ActionListener : implements
    ChromeDinosaur ..|> KeyListener : implements
    ChromeDinosaur *-- Block : dinosaur (1)
    ChromeDinosaur *-- "0..10" Block : cactusArray
```

## Relationship key

| Symbol | Meaning |
|---|---|
| `--|>` | Inheritance (extends) |
| `..|>` | Interface implementation |
| `*--` | Composition (owns / cannot exist independently) |
| `..>` | Dependency (creates / uses) |

## Notes

- `Block` is a non-static inner class of `ChromeDinosaur`, giving it implicit access to the outer class's image fields (`dinosaurImg`, `cactus1Img`, etc.).
- `ChromeDinosaur` holds exactly **one** `Block` as the dinosaur and **0 to 10** `Block` instances as cacti at any time (capped in `placeCactus()`).
- Both `dinosaur` and each cactus share the same `Block` type — there's no separate `Dinosaur`/`Cactus` subclass in the current design.

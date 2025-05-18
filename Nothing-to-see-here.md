---

**This guide is only compatible with version v4.0.0 or higher of Feather-Tui!**

---

# 0️⃣ Setup

## 📥 Installing

To install `Feather-Tui`, add the following line to your `Cargo.toml`. This guide assumes that the optional feature `reduce_abstraction` is enabled:

```toml
feather-tui = { version = "4.0.0", features = ["reduce_abstraction"] }
```

## 🔄 Import

Once installed, import the library. To make it easier to work with, we’ll use `tui` as an alias:

```rust
use feather_tui as tui;
```

## 🏗️ Main Function

The main function, or the function that is the entry point for your terminal UI code, should return a `FtuiResult<T>`. For this guide, I'll assume you're using the `main` function as the entry point for your terminal UI code. Here is how the `main` function should looks:

```rust
fn main() -> tui::FtuiResult<()> {
    Ok(())
}
```

---

# 1️⃣ Simple UI

Let's start by creating a simple terminal UI to understand the basics.

## 🫙 Container

The `Container` is a data structure used to store and organize UI components, including `Header`, `Option`, `Text`, `Separator`, and `Selector`. It is created using a `ContainerBuilder`.

### 🧩 Components

There are five components:

| Component  | Description                                                                                                                 |
| ---------- | --------------------------------------------------------------------------------------------------------------------------- |
| `Header`   | Serves as the header of a `Container`. It is displayed at the top of the `Container`.                                       |
| `Option`   | Interactive option in a `Container`. To make options selectable, a `Selector` must also be initialized for the `Container`. |
| `Text`     | Represents a text element in a `Container`. They can be customized using `TextFlags`.                                       |
| `Separator`| Acts as a separator, typically a horizontal line. They can be customized using `SeparatorStyle`.                            |
| `Selector` | Handles navigation and selection of `Option` components. It allows movement between options and selection of one.           |

For now, we’ll focus on the `Header` and `Text` components.

### 🚩 TextFlags

I mentioned earlier that `TextFlags` is for customizing the `Text` component but didn’t go into detail. Well, now’s the time to talk about them. There are three categories of flags, totaling 19 different options. Here’s a breakdown of the categories and what each flag does:

#### 🔹 Alignment

Wondering why there's no `ALIGN_LEFT`? That’s because left alignment is the default behavior.

| Flags          | Purpose                                    |
| -------------- | ------------------------------------------ |
| `ALIGN_RIGHT`  | Aligns text to the right of the renderer.  |
| `ALIGN_MIDDLE` | Centers text horizontally in the renderer. |
| `ALIGN_BOTTOM` | Aligns text to the bottom of the renderer. |

#### 🔹 Colors

No `COLOR_FORE`? That’s because foreground coloring is the default.

| Flags           | Purpose                                                                 |
| --------------- | ----------------------------------------------------------------------- |
| `COLOR_BACK`    | Applies the color to the background of the text. |
| `COLOR_BLACK`   | Apply the black color to the text component.                            |
| `COLOR_RED`     | Apply the red color to the text component.                              |
| `COLOR_GREEN`   | Apply the green color to the text component.                            |
| `COLOR_YELLOW`  | Apply the yellow color to the text component.                           |
| `COLOR_BLUE`    | Apply the blue color to the text component.                             |
| `COLOR_MAGENTA` | Apply the magenta color to the text component.                          |
| `COLOR_CYAN`    | Apply the cyan color to the text component.                             |
| `COLOR_WHITE`   | Apply the white color to the text component.                            |

#### 🔹 Style

| Flags           | Purpose                                           |
| --------------- | ------------------------------------------------- |
| `STYLE_BOLD`    | Make the text component **bold**                  |
| `STYLE_DIM`     | dim the text component                            |
| `STYLE_ITALIC`  | Make the text component _italic_.                 |
| `STYLE_UNDER`   | <u>Underlined</u> the text component.             |
| `STYLE_STRIKE`  | Applies ~~strike through~~ to the text component. |

You can combine as many `TextFlags` as you want using the [`bitwise OR operator`](https://en.wikipedia.org/wiki/Bitwise_operation#OR) (|). This gives you a flexible way to mix and match alignment, color, and style to suit your UI needs. Here is how you can combine flags to create a `Text` component that is aligned to the right, has the color red, and is underlined and bold:

```rust
TextFlags::ALIGN_RIGHT | TextFlags::COLOR_RED | TextFlags::STYLE_BOLD | TextFlags::STYLE_UNDER
```

> `Feather-Tui` uses [`ANSI escape sequences`](https://gist.github.com/fnky/458719343aabd01cfb17a3a4f7296797) to apply styles. However, not all terminal emulators support every sequence. This means some styles might not appear correctly depending on the terminal you're using. For the best experience and full styling support, I recommend using [`alacritty`](https://github.com/alacritty/alacritty)—it's the terminal I used to test all of `Feather-Tui`’s features.

### 📏 SeparatorStyle

I also mentioned earlier that The `SeparatorStyle` enum is for customizing the `Separator` component. There are five different styles for the `Separator` component. Here’s how each style looks:

| Styles         | Appearance                            |
| -------------- | ------------------------------------- |
| `Solid`        | ███████████████████                   |
| `Medium`       | ━━━━━━━━━━━━━━━━━━━                   |
| `Thin`         | ───────────────────                   |
| `Double`       | ═══════════════════                   |
| `Custom(char)` | A custom character for the separator. |

You can also choose between a normal or dotted separator using the respective constructors:

```rust
// A normal separator with the medium style
Separator::normal(SeparatorStyle::Medium);

// A dotted separator using '+' as the custom character
Separator::dotted(SeparatorStyle::Custom('+'));
```

### 🔨 Create A Container

To create a Container, use the ContainerBuilder. Below is an example that builds a container with a header, two Text components, and a Separator:

```rust
// This `Container` needs to be mutable if you plan to modify it later.
let mut container = tui::ContainerBuilder::new()
    .header("Hello, World!")?
    .text("Red Background Text!", tui::TextFlags::COLOR_RED_BACK)?
    .separator_normal(tui::SeparatorStyle::Medium)
    .text(
        "Blue, Bold, Italic, and Right-Aligned Text!",
        tui::TextFlags::COLOR_BLUE 
        | tui::TextFlags::STYLE_BOLD 
        | tui::TextFlags::STYLE_ITALIC | tui::TextFlags::ALIGN_RIGHT)?
    .build();
```

## 🖌️ Draw The UI

There are six steps to drawing the UI. Alternatively, for quick and simple use cases, you can use the `Container::draw` method to render a container directly without creating a `Renderer` or going through manual rendering steps. This is ideal for one-off renders. If you're planning to render multiple times, it's more efficient to create a `Renderer` and reuse it to avoid redundant setup. In such cases, `Renderer::simple_draw` offers a convenient way to streamline the process.

```rust
// Draw the container with a width and height of 60 and 30 using the Container::draw method.
// We are using the container we created earlier.
container.draw(40, 20);

// Draw the container with a width and height of 60 and 30 using the `Renderer::simple_draw` method.
let mut renderer = tui::Renderer::new(60, 30);

renderer.simple_draw(&mut container)?;
```

However if you're just getting started, it's recommended to follow these steps to better understand the rendering process. 

### 📺 Create A Renderer

To render and display our UI to the terminal, we'll need a `Renderer`. Here is how to create a `Renderer`:

```rust
// Create a Renderer with a dimension of 60x30 characters.
let mut renderer = tui::Renderer::new(60, 30);
```

You can also create a fullscreen renderer that fills the entire terminal window:

```rust
let mut renderer = tui::Renderer::fullscreen();
```

> The Renderer does not currently auto-resize when the terminal size changes. This is a planned feature and may be supported in a future update.

### 🔌 Readying The Terminal

Before drawing anything to the terminal, we have to prepare the terminal for rendering:

```rust
tui::ready()?;
```

### 🧹 Clearing The Renderer Buffer

Before rendering, we need to clear the `Renderer` buffer. This buffer holds the data that will be drawn to the screen:

```rust
renderer.clear();
```

### 🖼️ Rendering The Container

Now let's render the container, which populates the `Renderer` buffer with UI elements:

```rust
renderer.render(&mut container)?;
``` 

### 🖌️ Drawing The UI

Finally, we draw the UI to the terminal:

```rust
renderer.draw()?;
```

### ⚠️ Extra Step

So you can admire you terminal UI. Let's add a delay of 5 seconds before deinitializing:

```rust
std::thread::sleep(std::time::Duration::from_secs(5));
```

### 🛑 Deinitializing

Finally, restores the terminal state after rendering is done:

```rust
tui::unready()?;
```

## 📜 Full Code

Congratulations, we’re done! Or are we? Before we optimize our code, here’s the unoptimized version:

> When running the code, always run in release mode if possible.

```rust
use feather_tui as tui;

fn main () -> tui::FtuiResult<()> {
    let mut container = tui::ContainerBuilder::new()
        .header("Hello, World!")?
        .text("Red Background Text!", tui::TextFlags::COLOR_RED_BACK)?
        .separator_normal(tui::SeparatorStyle::Medium)
        .text(
            "Blue, Bold, Italic, and Right-Aligned Text!",
            tui::TextFlags::COLOR_BLUE 
            | tui::TextFlags::STYLE_BOLD 
            | tui::TextFlags::STYLE_ITALIC | tui::TextFlags::ALIGN_RIGHT)?
        .build();

    let mut renderer = tui::Renderer::new(60, 30);

    tui::ready()?;

    renderer.clear();
    renderer.render(&mut container)?;
    renderer.draw()?;

    std::thread::sleep(std::time::Duration::from_secs(5));
    tui::unready()?;

    Ok(())
}
```

> When running the code, always run in release mode if possible.

## 🎯 Optimized Code

This is an optimized version of the code. It uses the `Container::draw` method to render the container directly. This approach is ideal for one-off rendering scenarios like this. The result is shorter, cleaner, and easier to read—while producing the same visual output:

> When running the code, always run in release mode if possible.

```rust
use feather_tui as tui;

fn main () -> tui::FtuiResult<()> {
    tui::ready()?;

    tui::ContainerBuilder::new()
        .header("Hello, World!")?
        .text("Red Background Text!", tui::TextFlags::COLOR_RED_BACK)?
        .separator_normal(tui::SeparatorStyle::Medium)
        .text(
            "Blue, Bold, Italic, and Right-Aligned Text!",
            tui::TextFlags::COLOR_BLUE 
            | tui::TextFlags::STYLE_BOLD 
            | tui::TextFlags::STYLE_ITALIC | tui::TextFlags::ALIGN_RIGHT)?
        .build()
        .draw(60, 30)?;

    std::thread::sleep(std::time::Duration::from_secs(5));
    tui::unready()?;

    Ok(())
}
```

---

# 3️⃣ COMING SOON

For the mean time here are some example.

## Counter Example

Here’s a simple terminal UI counter that you can increment and decrement interactively.

> When running the code, always run in release mode if possible.

```rust
use feather_tui as tui;

fn container() -> tui::FtuiResult<(tui::Container, u16, u16, u16)>{
    let (mut increment_id, mut decrement_id, mut counter_id) = (0u16, 0u16, 0u16);

    let container = tui::ContainerBuilder::new()
        .header("Number Counter")?
        .option_id("Increment", None, &mut increment_id)?
        .option_id("Decrement", None, &mut decrement_id)?
        .separator_normal(tui::SeparatorStyle::Medium)
        .text_id(
            "0",
            tui::TextFlags::ALIGN_MIDDLE 
            | tui::TextFlags::COLOR_RED, &mut counter_id)?
        .selector_no_triggers()
        .text(
            "w, s, e to navigate / q to quit",
            tui::TextFlags::ALIGN_RIGHT 
            | tui::TextFlags::ALIGN_BOTTOM | tui::TextFlags::COLOR_YELLOW_BACK)?
        .build();

    Ok((container, increment_id, decrement_id, counter_id))
}

fn main() -> tui::FtuiResult<()> {
    let (mut container, increment_id, decrement_id, counter_id) = container()?;

    let mut renderer = tui::Renderer::fullscreen()?;
    let mut should_update = true;
    let mut counter = 0;

    tui::ready()?;

    loop {
        if container.option_mut(increment_id)?.is_selc() {
            counter += 1;
        }

        if container.option_mut(decrement_id)?.is_selc() {
            counter -= 1;
        }

        if should_update {
            container.text_mut(counter_id)?.set_label(counter.to_string());
            renderer.simple_draw(&mut container)?;
        }
        
        should_update = match tui::key_char()? {
            Some('q') => break,
            Some('w') => container.selector_up()?,
            Some('s') => container.selector_down()?,
            Some('e') => container.selector_select()?,
            _ => false,
        }
    }

    tui::unready()?;

    Ok(())
}
```

## Triggers And Callbacks

Here’s an example of how to use `Trigger`s and `Callback`s to create a simple static UI.

```rust
use feather_tui as tui;
use std::thread;
use std::time::Duration;

// Trigger function for 'w' key (move up)
tui::trg_new_trigger_func!(up_trig_func, key_char, {
    match tui::trigger::cast_arg::<Option<char>>(key_char)? {
        Some(c) => Ok(*c == 'w'),
        None => Ok(false),
    }
});

// Trigger function for 's' key (move down)
tui::trg_new_trigger_func!(down_trig_func, key_char, {
    match tui::trigger::cast_arg::<Option<char>>(key_char)? {
        Some(c) => Ok(*c == 's'),
        None => Ok(false),
    }
});

// Trigger function for 'e' key (select)
tui::trg_new_trigger_func!(selc_trig_func, key_char, {
    match tui::trigger::cast_arg::<Option<char>>(key_char)? {
        Some(c) => Ok(*c == 'e'),
        None => Ok(false),
    }
});

// Trigger function for 'q' key (quit)
tui::trg_new_trigger_func!(quit_trig_func, key_char, {
    match tui::trigger::cast_arg::<Option<char>>(key_char)? {
        Some(c) => Ok(*c == 'q'),
        None => Ok(false),
    }
});

// Callback function triggered when a menu option is selected
tui::cbk_new_callback_func!(callback_func, argument, {
    let number = tui::callback::cast_arg::<u32>(argument)?.to_string();

    // Show a simple confirmation message
    tui::ContainerBuilder::new()
        .header("Callback Trigger")?
        .text(
            &format!("Option {} selected", number),
            tui::TextFlags::COLOR_RED_BACK,
        )?
        .build()
        .draw_fullscreen()?;

    // Wait 1 second before returning
    thread::sleep(Duration::from_secs(1));

    Ok(())
});

fn tui_main() -> tui::FtuiResult<()> {
    // Read initial key press
    let mut key_char = tui::key_char()?;

    // Create a container with header, options, text, and a selector
    let mut container = tui::ContainerBuilder::new()
        .header("Main Menu")?
        .option("Option1", tui::Callback::new(callback_func, 1u32))?
        .option("Option2", tui::Callback::new(callback_func, 2u32))?
        .separator_normal(tui::SeparatorStyle::Thin)
        .text(
            "The line above is called a separator.",
            tui::TextFlags::ALIGN_MIDDLE | tui::TextFlags::COLOR_RED,
        )?
        .text(
            "w, s, e to navigate / q to quit",
            tui::TextFlags::COLOR_YELLOW_BACK
                | tui::TextFlags::ALIGN_BOTTOM
                | tui::TextFlags::ALIGN_RIGHT,
        )?
        .selector(
            tui::Trigger::new(up_trig_func, key_char),
            tui::Trigger::new(down_trig_func, key_char),
            tui::Trigger::new(selc_trig_func, key_char),
        )
        .build();

    let mut renderer = tui::Renderer::fullscreen()?;
    let mut quit_trig = tui::Trigger::new(quit_trig_func, key_char);
    let mut should_update = true;

    tui::ready()?; // Prepare the renderer

    // Main loop
    loop {
        // Get next key press
        key_char = tui::key_char()?;

        // Update trigger arguments
        container.selector_mut()?.update_trig_arg(key_char, key_char, key_char)?;
        quit_trig.update_arg(key_char);

        // Quit if 'q' is pressed
        if quit_trig.check()? {
            break;
        }

        // Redraw UI if needed
        if should_update {
            renderer.clear();
            renderer.render(&mut container)?;
            renderer.draw()?;
        }

        // Check for any updates (like selection)
        should_update = container.looper()?;
    }

    tui::unready()?; // Clean up renderer

    Ok(())
}

fn main() -> tui::FtuiResult<()> {
    match tui_main() {
        Err(e) => {
            tui::unready()?;

            if e == tui::FtuiError::RendererContainerTooBig {
                eprintln!("Terminal UI: Please increase your terminal size.");
            } else {
                eprintln!("{}", e);
            }

            return Err(e);
        }
        _ => return Ok(()),
    }
}
```

---
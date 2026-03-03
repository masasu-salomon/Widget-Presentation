# AnimatedContainer — Profile Card Demo

A Flutter demo app that uses **AnimatedContainer** to build a tap-to-expand profile card on a real-world profile screen (avatar, name, bio, stats, location). I used it so the card expands and collapses smoothly when you tap it, without writing a separate animation controller.

---

## Run the app

```bash
flutter pub get
flutter run
```

Pick a device (e.g. Android emulator or Chrome) when prompted, or use `flutter run -d <device_id>`.

---

## Three AnimatedContainer properties demonstrated

1. **`duration`** — How long the animation runs. Set to `Duration(seconds: 1)` so the card expands and collapses over one second. Changing this (e.g. to 200 ms or 2 seconds) makes the animation feel snappier or slower.

2. **`curve`** — The easing of the animation. Using `Curves.easeInOut` makes the motion start and end smoothly instead of at constant speed. Other options (e.g. `Curves.linear`, `Curves.bounceOut`) change how the transition feels.

3. **`padding`** — Inner spacing of the card. The value switches with state (e.g. 20 when collapsed, 24 when expanded) so the card animates its padding as it expands, making the expanded state easier to read.

---

## Screenshot

![Profile screen with expanded AnimatedContainer card](screenshot.png)

---

**In-class presentation date:** March 3, 2026

## Instruction

1. Install plugin and enable it in **Unreal Engine**.
2. Open `Project Settings -> Gameplay Tags` and create a few tags.
![Slide1](https://user-images.githubusercontent.com/946135/219866315-657f5242-ebba-41e6-9390-a58756037e8c.png)
3. Create any type of Actor in which you want to store the tags.
4. Add component `GameplayTags`. This is an `Actor Component` and is not part of the visual component hierarchy.
![Slide2](https://user-images.githubusercontent.com/946135/219866493-b8196d34-7c79-4a32-bda5-849698a685f8.png)
5. You can now manage tags in the component manually or via blueprint functions.
6. But the main thing is that you have direct access to those **Gameplay Tags** via Actor. It doesn't matter if a Component is added to Actor or not. If no Component is added, the functions are just ignored. This behavior is similar to events in interfaces.
7. Here is a few examples how to use this behavior:
![Slide3](https://user-images.githubusercontent.com/946135/219866726-e46f7a00-4fe4-46f3-a614-9c536421ec39.png)

That is all! 😼
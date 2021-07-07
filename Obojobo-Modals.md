# Here's a summary of every single modal contained on Obojobo.
### It is intended to facilitate testing and spotting bugs for us and future generations working on Obojobo. Feel free to update this list or ask me to update any info here 🙂

Key facts to remember:
* If an `onClose` method is not passed to a modal, we will automatically prevent that modal from closing with the `esc key`.
* If you prevent `esc` on a modal by not passing an `onClose` prop to it, don't forget to add to your modal a way for users to close it (e.g. cancel and ok buttons).
* Be aware of the `hideCloseButton` prop. Even if you would like for a modal to be closed with the `esc key`, giving it the `hideCloseButton`, will hide the X button on the modal's top right hand corder.

Modals on the editor:
1. **Iframe Properties Modal:** Allows X and esc.

2. **Figure Properties Modal:** Allows X and esc.

3. **Materia Widget Chunk's Widget Settings:** Allows X and esc.

4. **Materia Widget Chunk's Choose-a-widget Modal:** Does not allow esc.

5. **Assessment reset dialog:** uses `hideCloseButton`. Hides X button, but esc is still allowed

6. **Click on any node's `more-info-box` and then open its triggers modal (also applies to modal to add actions and triggers to obo's button nodes):** Allows X and esc.

7. **Figure properties modal:** Allows X and esc.

8. **Youtube properties modal:** Allows X and esc.

Modals on the dashboard:
1. **Clicking on the `More...` button as you select a module**: Allows X and esc.

2. **Clicking on the `Share` button as you select a module**: Allows X and esc.

Modals on the viewer:
@TODO
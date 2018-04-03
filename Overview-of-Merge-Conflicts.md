Luqmaan and Mateo want to make changes to the homepage in janis.

They both branch off of a branch called `html-conflict` at the same time.

Luqmaan makes these changes on a branch called `luqmaan`:

![image](https://user-images.githubusercontent.com/1275831/38097299-a25ae156-333a-11e8-8114-ae5d37a1dc10.png)

Mateo makes these changes on a branch called `mateo`:

![image](https://user-images.githubusercontent.com/1275831/38097345-bea7b384-333a-11e8-8ba3-fc8d9c030706.png)

Luqmaan merges the `luqmaan` branch into `html-conflict` first. Everything goes well.

When Mateo goes to merge the `mateo` branch, there's a probem:

![image](https://user-images.githubusercontent.com/1275831/38097584-6126b7b8-333b-11e8-97e7-2ba8ed9705f1.png)

That's because Luqmaan and Mateo both changed the same line of code (line 39, defaultMessage).

We can fix this using the Resolve Conflicts button on GitHub:


![image](https://user-images.githubusercontent.com/1275831/38097628-7b21ad12-333b-11e8-8121-671635a1b06c.png)

![image](https://user-images.githubusercontent.com/1275831/38097779-e62b0b94-333b-11e8-88d0-146b316db87c.png)

Its a little difficult to tell what's going on there, but we can fix it by choosing the changes we want and clicking the `Mark as resolved` button.

![image](https://user-images.githubusercontent.com/1275831/38097948-548360e6-333c-11e8-8eac-f5303d3fc0ed.png)

You could also use a tool that's specifically created for comparing changes, like kaleidoscopeapp.com.

![image](https://user-images.githubusercontent.com/1275831/38098206-053dd826-333d-11e8-8f46-f562280a81de.png)

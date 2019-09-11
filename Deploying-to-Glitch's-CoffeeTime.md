When your remix is ready to be merged into CoffeeTime proper, the easiest way to do this is via git fetch and git merge.

1. Open the [Glitch CoffeeTime app's console](https://glitch.com/edit/console.html?coffeetime)
2. Add your remix as a remote using the following command (with the indiciated parts changed accordingly):
```
git remote add REMOTE_NAME https://api.glitch.com/YOUR_REMIX_NAME/git
```
3. Now fetch from your remote
```
git fetch REMOTE_NAME
```
4. Now merge your remote
```
git merge REMOTE_NAME/master
```
5. Now test and make sure everything's working!
6. Once you're satisfied, clean up your remote if you're not planning to use it again:
```
git remote rm REMOTE_NAME
```
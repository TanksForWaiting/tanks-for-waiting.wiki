Targets are respawning again.

I think it's because the client hasn't finished refreshing their target list when another target comes in.

Targets are in database though so I'm confused.

The Remote Address is changing and a double delete request is being sent.
I believe since I have atomic set this is causing both targets to be found and not erroring until after it checks that everything is ok.

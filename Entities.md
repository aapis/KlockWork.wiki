Entities are the types of data the application will store, as well as the ways in which they connect to each other. The overall goal of the application is to allow you full control over how your data is structured so you can create a system that works for you.

## [Companies & Projects](#)

These are your top two levels of the data hierarchy. Companies can be assigned Projects, to which Jobs belong and all other entities are connected. People can be associated with companies and then referenced later using the `Person syntax`, which connects their contributions to the entity you are referring to (NOTE: this feature is on the roadmap and is not implemented in 1.0).

![Screenshot 2024-05-13 at 11 15 05 AM](https://github.com/aapis/KlockWork/assets/899633/27b2b379-0517-49ee-83d9-c02cf8998bcd)

## [Jobs](#)

Jobs are glue that holds all the different entities together. Notes and Tasks must be assigned to a Job before they can be used and referenced throughout the application.

![Screenshot 2024-05-13 at 11 19 33 AM](https://github.com/aapis/KlockWork/assets/899633/33a3a8dd-d893-4723-9a03-bfb50a1f68c9)

The currently selected job is highlighted next to the Job icon in the navigation.

![Screenshot 2024-05-13 at 11 27 40 AM](https://github.com/aapis/KlockWork/assets/899633/173064b1-c50a-42a4-a87c-36b1fa7a108b)

## [Notes](#)

Notes are simple text files, but they have some additional features to make them a bit more than a `note.txt` file.

1. A new version is created every time you save a note.
2. You can easily browse and restore old versions.
3. You can utilize the familiar `@syntax` to create references between your notes and other entities (NOTE: this feature is not available in 1.0).

## [Tasks](#)

Tasks themselves are simple, but can be a powerful tool when used with Views. You can create, edit, complete or cancel them.

![Screenshot 2024-05-13 at 11 27 10 AM](https://github.com/aapis/KlockWork/assets/899633/e49b92c1-3eba-4c3d-a040-36b3012ea5ee)

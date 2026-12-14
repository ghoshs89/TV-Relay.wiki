# UI modernization preview

The modernization builds are prereleases. Check the build and release status before installing. [GitHub Actions](https://github.com/ghoshs89/TV-Relay/actions/workflows/build.yml) · [Releases](https://github.com/ghoshs89/TV-Relay/releases)

## Home preview

On phones, swipe between featured titles and tap **View details**. On TV, move focus to change the artwork, ratings and summary. Open a title for the full ratings list and select **More** to expand a long synopsis.

**Continue watching** shows the time left on a movie or episode. Finish an episode and its card changes to the next available episode. Hold **OK**, press **Menu** or tap **•••** for playback options. Removing a card keeps its playback position. Playing it again brings it back.

Under **Settings → Library & guide → Home screen**, choose whether to include next episodes in Continue watching or keep **Up next** separate. Both rows must be enabled for the combined view. Customized layouts keep separate rows until you opt in. Phones also have a **Rotate featured titles** switch.

Ratings depend on available TMDB and MDBList data. TheReviewMonk is pending verification of a supported data source.

## Phones and tablets

- Use **Home**, **Live**, **Movies**, **Series**, and **Search** from the bottom bar. Wide tablets show the same destinations in a side rail.
- Use **Profile** for My list, Downloads, Settings, profile switching, and update availability.
- In **Live TV**, choose **Channels**, **Guide**, or **Find**. Portrait shows the schedule for one channel at a time. Pick a channel at the top of the schedule. Wider windows and TVs show the timeline.
- Open **Download…** on a series and choose **One episode** or **Whole season**. Completed episodes remain available under Downloads, grouped by series and season.

## TV remotes and playback

- Use the sidebar to switch destinations. Press Right to return to that destination's content. Reopening Live TV keeps its channels or guide view.
- In Movies or Series, **See all** opens the shelf as a grid. Back returns to the shelf. Use **Apply** to commit a filter draft and **Cancel** to discard it.
- In playback, Back first closes an open overlay or controls. With overlays closed, a single press leaves the player. Open **Channels** during live playback for **Previous channel** when it is available.

## Home on TV and phone

These captures come from the [emulator run for the navigation prerelease](https://github.com/ghoshs89/TV-Relay/actions/runs/49291887325). The demo library uses generated artwork and sample scores.

![TV Home with remaining time and ratings](Home-prerelease-tv.jpg)

[View the phone Home capture](https://github.com/ghoshs89/TV-Relay/wiki/Home-prerelease-phone.jpg)

![Phone Home carousel and Continue watching](Home-prerelease-phone.jpg)

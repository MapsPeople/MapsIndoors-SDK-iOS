# V4

### iOS Version Requirements <a href="#ios-version-requirements" id="ios-version-requirements"></a>

MapsIndoors iOS SDK v4 requires at least iOS 16 and Xcode 26 (with Mapbox, from 4.25.0, Xcode 26.5 or later is recommended).

{% include "../../../.gitbook/includes/cocoapods-is-soon-going-int....md" %}

{% hint style="info" %}
From 4.25.0, MapsIndoors uses Mapbox Maps SDK versions that Mapbox lists as compatible with Xcode 26.5. With Mapbox, use Xcode 26.5 or later.
{% endhint %}

{% include "../../../.gitbook/includes/ios-xcode-26-requirement.md" %}

### \[4.26.0] 2026-11-25

#### Changed

* The iOS SDK is no longer published to CocoaPods; 4.25.0 is the last version there. From 4.26.0 it ships as Swift packages and, for Mapbox, also as XCFrameworks.
* Updated the Mapbox Maps SDK to 11.35.0 (from 11.34.1). Apps that pin Mapbox packages themselves must move to MapboxMaps 11.35.0, MapboxCommon 24.35.0 and Turf 4.1.0, and apps that use the Mapbox Navigation SDK to 3.35.0. Apps that use XCFrameworks must replace all four Mapbox XCFrameworks. Mapbox now counts crashes and hangs in its own code with MetricKit and declares crash data in its privacy manifest, which changes the App Store privacy report of apps that use it. Mapbox lists Xcode 26.5 as compatible with this version; use Xcode 26.5 or later \[Mapbox only].
* Updated the Google Maps SDK to 11.2.0 (from 10.15.0). The map now shows Google's compass when it is rotated; to hide it, set `mapView.settings.compassButton = false`. Apps that add the Google Maps SDK themselves must move it to 11.2.0, and apps that use google-maps-ios-utils need 7.1.2 or later \[Google Maps only].

#### Fixed

* CVE-2026-111497, an out-of-bounds write in the Brotli library that Mapbox Common bundles, is fixed by the Mapbox update \[Mapbox only].

### \[4.25.0] 2026-11-25

#### Added

* `MPMapControl.cameraLimits` limits how far the user can zoom, pan, rotate and tilt the map. An `MPCameraLimits` sets a minimum and maximum zoom, bounds the camera cannot leave, a fixed bearing and a fixed tilt; each is optional. Zoom levels are on the same scale as `MPMapControl.mapsIndoorsZoom` on both map engines, and the SDK's own camera moves and fits stay inside the limits. A camera move the app makes on the map view itself is turned back to the limits once the camera settles. Setting `nil` removes the limits and restores the map view's own zoom range, gestures and compass. Set it on the main thread, and clear it before discarding the map control. On Mapbox, bounds also raise the minimum zoom so the view cannot show more than the bounds.

#### Changed

* Updated the Mapbox Maps SDK to 11.34.1 (from 11.25.0) \[Mapbox only].
* When two `MPDataSetCacheManager.addDataSet` calls for the same data set overlap, the one that does not add it now returns `nil`, as a call for a data set that already exists does. It returned a data set the cache manager does not keep, so caching settings and synchronizations made on it had no effect.
* When a route network cannot be downloaded and none is cached, routing now fails with the cause, such as no connection or a timeout. It always failed with `routeNetworkNotFound`.

#### Fixed

* Getting locations while the SDK reloads or updates them no longer crashes the app.
* Cancelling a data set synchronization with `cancelSynchronization()` or `cancelSynchronizationOfCacheItems(_:)` no longer crashes the app or stops every later synchronization from finishing.
* `MPRoute.findNearestRouteSegmentPathFromPoint(_:floorIndex:)` no longer crashes on a route with a step that has no line.
* `load(apiKey:)` called right after the app launches now checks the API key. Until the device's network status was known, any key was accepted, and an invalid one only showed up later as a failed synchronization.
* Loading or synchronizing a solution no longer hangs when a file it needs is already being downloaded for another call, and a file asked for twice at once is downloaded once.
* Offline routes now join the route network on the nearest edge on the start's and destination's floor. They could join past a dead end or on an edge leading away, which drew a detour and gave the route an extra step and a wrong first instruction.
* Offline routes now report a turn whose directions lie either side of due south as that turn. It was reported as straight on and merged into the step before, so the turn was missing from the route, and a U-turn across due south was given on the wrong side.
* Live Data on the map now keeps updating after the connection drops, and after the app has been in the background for more than a minute.
* Live updates that arrive before Live Data is connected are now each delivered once. A listener could get them several times, and an update that arrived during the delivery was dropped.
* `MPLocation.getLiveValue(forKey:domainType:)` now returns the location's live value for the key, or `nil` when the live update has none. It never returned a value.
* A copy of an `MPLiveUpdate`, and one that has been encoded and decoded, now keeps the update's properties, so its values no longer read as their defaults. Equal `MPLiveUpdateTopic`s now have the same hash, so sets and dictionaries treat them as one, and a topic now decodes from JSON that leaves out its empty keys.
* An `MPDisplayRule` that has been encoded and decoded now keeps its colors and its icon placement. Every color came back unset and fell back to its default.
* Calling `reset()` on the display rule of a floor, building or venue location no longer shows it on the map.
* A location built with `MPLocationUpdate.updateWithLocation(location:)` now keeps a `name` property as one of its fields when other properties are fields too.
* `MPLocation.entityIsPoint` is now `true` only for a location whose geometry is a point. It was `true` for every location, rooms included.
* Images loaded at a size from the MapsIndoors media server, such as location icons, now keep their URL's own query, such as the version number the CMS gives an icon.
* `squaredDistanceToClosestEdge` on `MPPolygonGeometry` and `MPMultiPolygonGeometry` now measures to the polygon's corners as well as its edges, so a point near a corner no longer gets a farther edge's distance. Calls from several threads at once no longer return each other's distances.
* Where point locations overlap, the same one is now shown, or drawn on top, on every launch of the app.
* With clustering on, each cluster is now drawn once per render. An `MPCustomClusterIcon` was asked for each cluster's icon twice for every location in it, and on Mapbox see-through cluster icons came out darker than supplied.
* When `setFilter(filter:behavior:)` is called again before the camera has moved for the previous filter, only the latest filter now moves the camera. The camera could end on the first filter's locations while the map showed the second.
* After a floor change, the previous floor's wall shadows no longer stay on the map until the camera moves \[Mapbox only].
* Routes that combine indoor and outdoor travel no longer fail when one origin and destination pair cannot be routed, or when the directions query has an arrival or departure time. Only the pairs routing uses are now requested and billed, and as many points as the Mapbox Matrix API allows are compared, so routing can choose among more of a venue's entrances \[Mapbox only].
* A flat label now turns with the camera when the map is rotated without zooming. It could stay upside down until the zoom changed by a whole level \[Mapbox only].
* With `MPMapControl.expandedTapAreaEnabled` set to `false`, a location drawn as its label alone, and a flat label, can now be selected by a tap anywhere on the label. A tap far from the location's point selected nothing, or what was drawn underneath \[Mapbox only].
* Overlapping rooms of the same size no longer swap which one is drawn on top from one render to the next \[Mapbox only].
* When the camera is fitted to a route or to bounds with uneven padding, such as a bottom sheet, the route now sits in the middle of the space the padding leaves. The padding was counted twice, so the route sat off center and could run under the padding \[Mapbox only].
* An open info window now moves with its location, and follows a change of its icon, when the map is rendered again. It stayed where it was opened \[Mapbox only].
* The accuracy circle around the user's position is now drawn at its display rule's opacity. It was drawn fainter, and not at all at full opacity \[Mapbox only].
* `animate(pos:)` and `animate(target:zoom:)` on the map provider's `cameraOperator` now go to the zoom they are given, as on Google Maps. They zoomed one level closer, so an app that passed one level less to make up for it now ends one level further out \[Mapbox only].

### \[4.24.2] 2026-11-17

#### Added

* `MPSettings3D.hideLandmarks` sets whether Mapbox Standard's 3D landmark models are hidden while the map shows MapsIndoors content. Landmarks cannot be faded like other base-map buildings, so under a tilted camera they can stand in front of a venue's floor plan and its locations. It defaults to `true`. An app can change it on the loaded solution's `config.settings3D`, and has to set it again after each `synchronize()` or new API key, which reload the solution's config \[Mapbox only].
* The SDK's text is now available in Arabic.

#### Changed

* Mapbox Standard's 3D landmark models are now hidden from the zoom level where base-map buildings start to fade, and shown again when zoomed out. Landmarks the map style switches off stay hidden. Set `MPSettings3D.hideLandmarks` to `false` to keep them \[Mapbox only].
* The My Location button now centers the map on the user unless the app's `GMSMapViewDelegate` returns `true` from `didTapMyLocationButton(for:)`. Without that method the button did nothing, and returning `true` did not stop the map from centering \[Google Maps only].
* `MPHighway` values that name the same way type are now equal, with `==`, `isEqual(_:)` and in sets. Each value used to be equal only to itself.
* `load()` now waits for a language change's re-synchronization or a `synchronize()` that is already running, and `awaitShutdownCompletion()` after `shutdown()` waits for it too. They could run at the same time.

#### Fixed

* Offline routing now avoids the way types in `MPDirectionsQuery.avoidWayTypes`, and lists them in the route's `restrictions`, as online routing does.
* Routing now picks up a route network that changed on the server after the next load, synchronization or app launch. The SDK kept using the route network it had cached, and when that route network had been replaced, every route in the venue failed.
* In a language the SDK has no translation for, its text now shows in English. It showed internal keys instead, for example on route markers and in VoiceOver announcements.
* In right-to-left languages, the arrow on a route's floor-change button now points at the destination floor.
* Creating an `MPMapConfig` with `init(mapBoxView:accessToken:)` off the main thread no longer crashes \[Mapbox only].
* The map no longer crashes intermittently when it draws location markers \[Mapbox only].
* A route shown or cleared while the map style is loading, such as right after the map is created, is now applied once the style has loaded. It was dropped, so the map showed no route or kept the cleared one \[Mapbox only].
* When zooming back in from the overview, 3D models and floor plans now appear as soon as the zoom enters their zoom range. They could be missing for a few seconds, until the zoom gesture ended \[Mapbox only].
* Routes that combine indoor and outdoor travel now choose a venue's exit and entrance by the travel costs from the origin to the destination. The costs of the opposite direction were used \[Mapbox only].
* An app's own `GMSMapViewDelegate` now receives info-window taps when it has no custom info window, and overlay taps when it does not handle marker taps \[Google Maps only].
* Camera positions made with `MPCameraPosition.camera(target:zoom:)` now keep the target and zoom they were given. They came back at latitude 0, longitude 0 and zoom 0 \[Google Maps only].
* Holes in rooms and floor plans are now cut out of them. They were drawn filled, on top of the shape, and could be tapped \[Google Maps only].
* When the camera is fitted to a route, the route now stays inside the padding and sits in the middle of the space the padding leaves. Part of it could end up under the padding, and with uneven padding, such as a bottom sheet, one end could be covered \[Google Maps only].
* Routes that combine indoor and outdoor travel now choose a venue's exit and entrance by the route's travel mode, times and language when the API key is limited to the legacy Distance Matrix API. A request at Google's size limit no longer leaves out a destination \[Google Maps only].

### \[4.24.1] 2026-11-04

{% hint style="warning" %}
The CocoaPods distribution of this version will be available when the CocoaPods repository re-opens for submissions on November 6. See [the CocoaPods blog](https://blog.cocoapods.org/CocoaPods-Specs-Repo/) for more details.

Consider this as another reminder to switch to using the Swift Package Manager distribution of MapsIndoors (see above).
{% endhint %}

#### Added

* `MPMapsIndoors.registerMapboxBaseMapCache()` lets an app cache base-map tiles with `synchronizeBaseMapTiles` before it creates a map. Call it on the main thread, and set `MapboxOptions.accessToken` before syncing. Until a map exists, the MapsIndoors style is cached, so an app that uses its own style should create its map first \[Mapbox only].
* `MPFloorSelectorControl.bottomInset` keeps space at the bottom of the map for the app's own controls, such as a locate button or a tab bar. Unless the app manages the floor selector's layout itself, the selector stops above it.

#### Changed

* An unset `MPFloorSelectorControl.maxHeight` now follows the superview's height, including after a rotation, and reading it returns the height in effect. Setting it to `0` returns the selector to its automatic height; a value the app sets is used as given.

#### Fixed

* With `mapPadding` set and the user's position shown, the SDK now selects the building the user is in when the app moves the camera to keep the user at its center. Near a neighboring building, it could select that building instead and show its floors in the floor selector \[Mapbox only].
* The floor selector no longer runs past the bottom of a short screen or a landscape screen, where its lowest floors could be hidden. It always shows at least one floor, and keeps the selected floor in view.
* Walls and extruded rooms no longer change shape or flicker while the map is panned or zoomed, most visibly at lower zoom levels \[Mapbox only].

### \[4.24.0] 2026-10-27

#### Added

* The map now opens on the venue instead of on the zoomed-out globe while the solution loads. Before the map view is created, the SDK fetches a small camera payload for the solution's venues, so the first frame already shows the venue. The fetch gives up after one second, and a launch never fails because of it.
* `MPMapConfig.initialVenue` names the venue the map opens on, by its administrative id, for a solution with more than one venue. A solution with one venue needs nothing. A solution with several venues and no `initialVenue` gets no initial view, and the SDK logs why. Set it right after creating the `MPMapConfig`; the value is shared by every config, and creating another config clears it. If an app still selects the default venue once data has loaded, the map opens on the named venue and then moves away from it, and the SDK logs a warning.
* `MPMapControlDelegate.didFinishInitialRender()` is called once per map control, when the first render with a Location in view reaches the map. Use it to end a loading state: loading the SDK and creating the map control both complete before anything is drawn. Set the delegate as soon as the map control is created; a delegate set later is told on the next render with content.
* `MPMapControl.visibleRegion()` returns the area of the map currently on screen, inside the map padding and with tilt and bearing taken into account. `MPMapControl.visibility(of:)` reports whether a Location is fully on screen, partly on screen or not on screen, as an `MPLocationVisibility`. Call them from `cameraIdle()` to react when the camera comes to rest.
* `MPMapsIndoors.shared.apply(language:)` sets the SDK language and returns once the content has been re-synchronized in that language. It throws when the re-synchronization cannot run.
* VoiceOver now reads the default info window as a single element named after the location. It is a button when the app implements `didTapInfoWindow`, and static text otherwise. When an info window is shown, VoiceOver focus moves to it \[Mapbox only]; set `MPMapConfig.moveAccessibilityFocusToInfoWindow` to `false` to keep focus where it is. A custom info window VoiceOver has nothing to read on does not take focus, and the selected location is announced instead. On Google Maps the info window is drawn into the map, so the selected location is announced.
* The floor selector now tells VoiceOver which floor each button selects ("Level" followed by the floor name), which floor is selected, and which floor holds the user's position. The selector itself is labelled "Floor selector".
* The MapsIndoors Mapbox SDK is now also available as an XCFramework, for apps that cannot use Swift Package Manager or CocoaPods. MapboxMaps is linked dynamically, so embed Mapbox's own XCFrameworks for MapboxMaps 11.25.0 alongside it.

#### Changed

* The default map style is now Mapbox Standard, and the base map's 3D buildings are faded by the alpha of the style's `colorBuildings`. The fade now works the same online and offline, and keeps the building color of a custom style \[Mapbox only].
* The floor selector buttons are now at least 44 × 44 points, and still grow with the floor name and the user's text size. The selector stays where it was on screen. An app that sets `MPFloorSelectorControl.disableAutomaticLayoutManagement` still sizes the buttons from its own width, and the SDK logs once when that makes them smaller than 44 points.
* `synchronize()` now waits for a language change's re-synchronization to finish before it starts. The two used to run at the same time, which could leave location lookups and searches with no results. Canceling the task that awaits `synchronize()` now cancels the synchronization.
* Each `.dSYMs.zip` in the release now holds only the dSYM for its own framework. The zips also carried the dSYMs of other frameworks, so merging them all into one folder could replace a matching dSYM with one that does not match.
* `MPSubscriptionClient.delegate` is now declared as `MPSubscriptionClientDelegate!`, because a client holds its delegate weakly. A custom `MPSubscriptionClient` implementation has to change the type of its `delegate` property to match.

#### Fixed

* Location icons hidden below their display rule's `zoomFrom` now come back when the user zooms in again. They could stay missing until the map was recreated \[Mapbox only].
* Above the transition level, base-map 3D buildings inside a venue no longer show through under a tilted camera, and 2D models no longer sit on their rooftops. The base map's 3D content is now clipped out of every venue from the transition level up, whether or not the solution has the clip layer module \[Mapbox only].

### \[4.23.0] 2026-10-15

#### Added

* Location icons can now grow as the user zooms in. The solution sets a zoom band, and each icon grows across that band up to the factor set on its display rule; a label keeps clear of its icon as the icon grows. `MPDisplayRule.iconZoomFactor` sets the factor an icon reaches at the top of the band. It defaults to `1.0`, which leaves the icon unchanged, and must be finite, above `0` and at most `4`; a value outside that range is ignored and logged. `MPSolutionConfig.iconScaleZoomFrom` and `iconScaleZoomTo` hold the band in MapsIndoors zoom levels, and `iconScaleZoomBand` returns it as an `MPIconScaleZoomBand`. A solution with neither bound set does not scale its icons, and a band that is inverted, outside zoom levels 1 to 24 or not finite turns scaling off instead of being clamped \[Mapbox only].
* `MPMapConfig.cameraAnimationsEnabled` lets an app make the camera moves the SDK performs instant for every user: selecting a location, `goTo(entity:)`, fitting a highlight or filter, tapping a cluster, and fitting a route on screen. It defaults to `true` and is read when the map control is created. It does not affect the user's own gestures, or camera moves an app makes on the map view directly.
* With VoiceOver running, the map now announces floor changes, the selected location, highlighted locations, and when a route or a different route leg is shown.

#### Changed

* Camera moves performed by the SDK now respect the Reduce Motion setting in iOS Accessibility, and are applied instantly while it is on. `MPDirectionsRendererOptions.forceAnimation` still animates the route fit, unless `cameraAnimationsEnabled` is `false`.
* Text in the floor selector, the default info window and the route leg buttons on the map now follows the user's preferred text size, up to twice its default size. The size comes from the map view, so an app that overrides the text size for its map screen gets that size on the map too. At the default text size, a long floor name now widens the floor selector instead of being shrunk to fit, and the floor holding the user's position is shown in bold at the same size as the other floor names. An app that sets `MPFloorSelectorControl.disableAutomaticLayoutManagement` still controls the selector's width.

#### Fixed

* Calling `clearHighlight()`, or `setHighlight` again, right after `setHighlight` could leave the earlier highlight drawn on the map and still move the camera to it. The earlier highlight is now discarded.
* A route request made while the device is offline now fails with an error when the route network cannot be loaded, instead of never completing.
* `MPMapsIndoors.shared.fetchAuthDetails()` no longer hangs when it is called again before the authentication details arrive, or when `load(apiKey:)` is called while it waits; it then returns `nil`.

### \[4.22.0] 2026-10-02

#### Added

* More public types now conform to `Sendable`, so they can be passed between actors and tasks in strict-concurrency code: `MPGeoBounds`, `MPHighway`, `MPLiveUpdate` and its subclasses, `MPLiveUpdateTopic`, `MPLiveTopicCriteria`, and the enums `MPCameraViewFitMode`, `MPCollisionHandling`, `MPHighwayType`, `MPLocationBaseType`, `MPRouteAnimationType`, `MPRouteArrowStyle`, `MPRouteStampType`, `MPStrokeStyle`, `MPSubscriptionState` and `MPTravelMode`.

#### Changed

* All MapsIndoors modules (`MapsIndoors`, `MapsIndoorsCore`, `MapsIndoorsGoogleMaps` and `MapsIndoorsMapbox`) are now built in the Swift 6 language mode, with complete strict concurrency checking.
* `MPSelectionBehavior.default` now returns a new instance on every read, as `MPFilterBehavior.default` and `MPHighlightBehavior.default` already do. Changing `maxZoom` on the instance it returned used to change it for every later caller too, including the selection made when a user taps a location.
* SDK log messages that report an `MPError` now include its error code alongside the description.

#### Fixed

* Setting `MPMapControl.showUserPosition` from a background thread no longer crashes the app. Reading `cameraPosition` from a background thread no longer crashes either; it logs an error and returns the current position.
* Location icons and their labels now stay on their floor when the camera is tilted, as on Google Maps. They were raised onto the roof of any 3D building or extrusion beneath them, including the base map's own buildings while faded out, so in a tall building they could appear far from their location \[Mapbox only].
* `MPMapsIndoors.shared.getDefaultVenue()` now returns the venue set as the solution's default in the CMS; it returned `nil` instead. On a solution with several venues, the floor applied when the map first loaded could therefore come from a different venue on each launch.
* `MPPoint.distanceTo(_:)` now returns the correct distance between points at different longitudes, where it returned a wrong distance or `NaN`.
* When a pan or zoom brings another building into view, the floor selector now switches to it. The map update at the end of the gesture could be skipped while another was still being drawn, which left the floor selector on the previous building until the camera moved again.
* `MPDataSetCacheManager.estimateBaseMapTileSize()` and `estimateBaseMapTileSize(_:)` now measure the style the map is rendering, which is the style `synchronizeBaseMapTiles(progress:)` downloads. For an app that has replaced the MapsIndoors style with its own, the estimate described the MapsIndoors style instead \[Mapbox only].
* Fixed data races when a solution is loaded while map controls are being created or released, when `userRoles` is changed from more than one thread, when the map's filter changes during a location lookup, and when a data-set synchronization is canceled just as it completes. Changing `userRoles` several times in quick succession now always leaves the last value applied.

### \[4.21.0] 2026-09-21

#### Added

* The base-map tile cache can now be inspected and budgeted before it is filled \[Mapbox only]:
  * `MPDataSetCacheManager.estimateBaseMapTileSize()`, or `estimateBaseMapTileSize(_:)` for a subset, returns an `MPBaseMapSizeEstimate` describing what the download would cost — without downloading anything. Use it to show a size before caching; it takes real time on a many-venue solution, so present it as an asynchronous operation.
  * `MPDataSetCacheManager.isBaseMapCachingSupported` reports whether the active map provider can cache base-map tiles at all, so a host can hide the control instead of discovering the answer through `MPError.baseMapCachingNotSupported`.
  * `MPDataSetCacheItem` now exposes the base-map counterparts of its content-cache properties: `baseMapCacheSize`, `baseMapTilesCachedTimestamp` and `isCachingBaseMapTiles`.
  * Overlapping base-map syncs of the same data set are rejected with the new `MPError.baseMapCachingAlreadyInProgress`. Syncing a different data set concurrently is still allowed.
* `MPMapControl.expandedTapAreaEnabled` lets an app require a tap to land on the location itself. It defaults to `true`, which is the existing behaviour: the SDK also looks a short distance around the tap, so a small icon, or one drawn offset from its coordinate, stays selectable. Set it to `false` on a map with large, densely placed icons, where looking around the tap can select a neighbour the user did not aim at. Honoured by the Mapbox provider; the Google Maps provider hit-tests the icon itself, so the setting has no effect there. Two consequences on Mapbox before turning it off:
  * A location's label is drawn as part of its icon's symbol, so a tap on the label no longer selects that location — it selects whatever else is drawn underneath, commonly the room or building it sits on, so a detail sheet can still open for a _different_ location.
  * Icon size and anchor come from the display rule, so a solution whose icons are drawn more than 44pt from their coordinate will find taps near the top of those icons stop working.
* `MPError` now conforms to `CaseIterable`.

#### Changed

* Caching base-map tiles now caches the style the map is actually rendering, so an app that has replaced the MapsIndoors style with its own gets that style's resources cached and still renders offline \[Mapbox only].
* `MPError.localizedDescription` now carries the same text as `description` instead of Foundation's generic "The operation couldn't be completed" fallback. The text is English developer-facing diagnostics — switch on the case, or on `NSError.code`, for user-facing copy.
* `containsCoordinate` on `MPPolygonGeometry` and `MPMultiPolygonGeometry` now excludes coordinates that fall inside a polygon hole, and `ignorePolygonHoles` now has an effect. A coordinate in a courtyard therefore resolves the venue but no building and no floor, where it previously resolved the building.
* `MPDataSetCache.haveBundledData` is deprecated and always `false`. Shipping data inside the app as a `res/mi_sync_*.json` set has been removed; the tooling that produced those files was never updated past MapsIndoors 4.0. Populate a data set by synchronizing it.
* The SDK no longer links SSZipArchive. Its Objective-C class collided with any host app that also linked it, which dyld resolves by discarding one copy process-wide. Tile packages are now extracted by a MapsIndoors-internal reader with no Objective-C classes.
* Route and leg instructions now resolve floor names from the solution's building data rather than only from the routing response, so a connector step names the floor it arrives at even when the graph carries no name for it.

#### Fixed

* Changing the SDK language now re-synchronizes content. Setting it previously did nothing beyond assigning it, so venue, building and floor lookups resolved nothing for the rest of the session, taking "Enter"/"Exit" instructions, offline leg addresses and `location.building` on live-data updates with them, and leaving location names in the previous language.
* A solution load that lands in the window just after a network transition now recovers. It was a one-shot, so the SDK stayed empty for the life of the process; it is now retried on a bounded schedule that restarts when the network path changes.
* A session-token refresh no longer strands callers waiting on it, and a lost completion can no longer wedge the retry policy for the life of the process.
* A downloaded tile package is served to the offline map again \[Mapbox only]. Since 4.20.0, losing the network left the raster source on the online template, so a floor plan that had been downloaded did not render.
* Extracting a tile package is now atomic. A sync that failed or was cancelled part-way left the served folder holding a mix of two package versions; it is now either its previous contents or the new package. Files belonging to an older package that the newer one does not contain are also pruned, where they previously lingered.
* Setting `hideMapboxLogo` or `padding` from a background thread no longer crashes the process \[Mapbox only].
* A leg's `start_address` and `end_address` are now derived from the leg's own endpoints rather than an interior step's far end, so a leg that follows a floor change is no longer addressed by the floor the user has not reached yet.
* A connector whose destination floor cannot be named no longer produces "Take elevator to level "; a venue with no name no longer produces ", Outside".
* A display rule is now decoded field by field, so one value the SDK cannot read costs that field instead of emptying the whole rule. String-spelled numerics are coerced, and an unreadable label graphic no longer empties the entire label style.
* A `Point` geometry with fewer than two coordinates is now rejected when it is decoded, rather than trapping later on the first coordinate access. A single unreadable element in a list no longer costs the whole object.
* Closed the remaining over-release races in the SDK's asynchronous teardown paths.

### \[4.20.0] 2026-08-31

#### Added

* Base-map tiles can now be cached for offline use, so the outdoor map around a solution's venues still renders with no network \[Mapbox only]:
  * Enable it per data set with `MPDataSetCacheManager.addDataSet(_:cachingScope:baseMapTilesEnabled:)` or `setBaseMapTilesEnabled(_:cacheItem:)`, then download with `synchronizeBaseMapTiles(progress:)`, or `synchronizeBaseMapTiles(_:progress:)` for a subset.
  * Base-map tiles are cached and synchronized independently of the MapsIndoors content cached by `synchronizeContent()`, and are removed with the data set.
  * A provider that cannot cache base-map tiles reports the new `MPError.baseMapCachingNotSupported`.
* Building entrances can now be styled like any other connector on a route, through a new `entry` icon on `MPLegBoundaryIcons` and the matching CMS `legBoundaryIcons.entry` key. The icon is drawn wherever the route crosses an external door: at a leg boundary, partway through a leg, or where an outdoor route meets the indoor one. Entrances are also exposed as the `entry` case on `MPHighway` and `MPHighwayType`, and apps implementing `MPRouteMarkerDelegate` now receive an `entrance_<legIndex>_<stepIndex>` marker tag.
* MapsIndoors Insights now reports how a solution is used: a venue being loaded, a location being clicked or opened from a search, a search settling, and directions being started and completed.
  * Call the new `MPDirectionsRenderer.finishGuidance()` when the user arrives or ends navigation, or `finishGuidance(usagePercentage:)` to supply how much of the route was traveled when your app tracks progress itself. `clear()` finishes guidance implicitly.
* `MPRouteArrowStyle` now conforms to `CaseIterable`.

#### Changed

* The route line now draws within the MapsIndoors layer order rather than above every layer, so 3D models, walls and room extrusions now cover the part of a route that passes behind them. The route's start and destination markers are unaffected \[Mapbox only].
* `MPDirectionsRendererOptions.legBoundaryIcons` now resolves field by field over the solution's CMS icons instead of replacing them wholesale, so overriding one connector keeps the CMS icons for the rest. An unset `scale` likewise keeps the CMS scale.
* `MPNotificationDirectionsRenderingStarted` and `MPNotificationDirectionsRenderingStopped` now track whether the route is painted rather than whether one is active, so toggling `isRouteVisible` posts them: hiding posts `Stopped`, showing posts `Started`. Neither was posted on a visibility change before.
* `MPMapControl.cameraPosition` and `mapsIndoorsZoom` must be read on the main thread. A read from a background thread now logs an error and returns the current value.

#### Fixed

* The map no longer turns transparent, and floor plans no longer disappear, after the tile source's URL template changes \[Mapbox only].
* The blue dot showing the user's position is no longer hidden underneath the route line on a map that does not use the MapsIndoors style. A single failed layer update no longer stops the remaining MapsIndoors layers from being added \[Mapbox only].
* The Mapbox attribution button no longer overlaps the Mapbox logo; it now sits beside it, centered on the logo. Attribution remains visible and tappable \[Mapbox only].
* A solution whose display rules omit the icon resolution limit no longer renders an empty map; only 2D models are skipped, and the remaining locations still draw.
* Computing a route that merges adjacent transit legs into a single step no longer crashes.
* Selecting a floor that exists only in a building standing inside a larger site outline now selects that building, instead of resolving back to the site and discarding the selection.
* The route rendering notifications and the corresponding analytics event are no longer sent for a render that drew nothing.
* Live data subscriptions no longer retain their delegate, which kept the delegate and the subscription client alive after they should have been released.
* Resolving floor names for a route no longer loads every venue's buildings unless a name is actually missing, and the blue dot's icon-resolution watchdog is now canceled as soon as the icon resolves.

### \[4.19.2] 2026-08-25

#### Added

* Added `MPLocation.isSelectable`, which reports whether a location can be selected once the setting has been resolved from the location, its type, or the solution.
* Routing requests can now be canceled with `MPDirectionsRequestToken`, passed to `MPDirectionsService.routingWith(query:token:)`, and report `MPError.requestCancelled` when canceled.
* Added `MPMapsIndoors.shared.requestTimeout` to set the timeout applied to routing requests, which report `MPError.requestTimedOut` when it elapses.

#### Changed

* Network and decoding failures now surface as an `MPError` describing the cause rather than the underlying system error.

### \[4.19.1] 2026-08-17

#### Fixed

* Fixed race conditions when caching a building's bounding box and when its geometry is replaced by a data sync while being read.
* The blue dot showing the user's position no longer freezes while position updates keep arriving.
* Route coordinates now carry the floor's name when the routing response leaves it out, so floor-change labels read the floor name instead of the raw index.

### \[4.19.0] 2026-07-30

#### Added

* Route styling is now configured through a single `MPDirectionsRendererOptions` object on `MPDirectionsRenderer.options`:
  * Route line styling: color, opacity, weight, and a solid, dashed or dotted stroke style.
  * An optional halo drawn around the route line.
  * A separately styled overlay that animates along the route as `flow`, `pulse` or `comet` (or `none`).
  * Repeating direction indicators along the line, from five built-in arrow shapes or a custom image.
  * Custom start and destination markers with their own icons and labels.
  * Per-connector-type icons at floor changes.
  * A cap on how far a route fit zooms in.
  * A 3D elevated route line \[Mapbox only].
  * Route animation respects the system Reduce Motion setting unless `forceAnimation` is set.
  * The same configuration can be set per solution in the CMS and is applied automatically, exposed as `MPSolutionConfig.directionsRendererConfig`.
  * Precedence when the same setting is defined in more than one place: options set in code override `MPSolutionConfig.directionsRendererConfig`, which overrides the SDK default.
* Added step-level route navigation alongside the existing leg-level API: `routeStepIndex`, `nextStep()` and `previousStep()`, with an `onStepSelected(stepIndex:)` delegate callback. A route can also be shown and hidden with `isRouteVisible`, and the leg buttons toggled while a route is displayed with `showRouteLegButtons`.
* Added `MPMapControl.userPositionOpacityOverride` to opt out of dimming the user's position when it is on a floor other than the one displayed. Set a value to apply that opacity on every floor; leave it unset to keep the current behavior.

#### Changed

* The default route appearance has changed. Previously the route drew a wide line at 30% opacity with a narrower full-color line animating along it; it now draws a solid line with a thinner, lighter overlay traveling along it, and the halo around the line is off by default. Set the corresponding `MPDirectionsRendererOptions` properties to restore a previous look.
* Redrawing a route that is already shown — for example on a floor change, or when changing leg — no longer re-sends the route rendering start and stop notifications or the corresponding analytics event. Setting `routeLegIndex` to the value it already holds no longer triggers `onLegSelected`.
* Data providers now serve from an in-memory cache before going to the network, removing redundant requests within a session. The cache is cleared when a solution is loaded or synchronized.
* Updated the Google Maps SDK to 10.15.0 (from 9.4.0) and the Mapbox Maps SDK to 11.25.0 (from 11.18.2).

#### Deprecated

* `MPDirectionsRenderer.fitBounds`, `padding`, `pathColor` and `backgroundColor` are deprecated in favor of `fitBounds`, `fitBoundsPadding`, `strokeColor` and `backgroundColor` on `MPDirectionsRendererOptions`. The existing properties continue to work.

#### Fixed

* Fixed a crash caused by concurrent access while rendering on Google Maps.
* Fixed data races in the shared native library.
* Fixed data races in the route flow animation, which now runs on a native display-synchronized animator.
* Filtered searches no longer risk blocking a thread while converting filters, which could stall other concurrent work.
* Route camera fits now honor the solution's automated zoom limit on Google Maps, which previously ignored it. Mapbox was unaffected.

### \[4.18.1] 2026-07-15

#### Fixed

* Computing an offline route that avoids two or more way types (for example stairs and escalators) no longer crashes.
* Fixed a startup crash when loading the Mapbox map style with a dynamically issued access token, where the style-load callback could fire more than once \[Mapbox only].
* On an offline cold start (the app relaunched with no network), venue and location data now loads from the on-disk cache instead of `load()` never becoming ready. Previously a fresh offline launch showed no content even when the dataset had been cached during an earlier online session.
* A single malformed marker or 2D-model image from the backend no longer aborts rendering of the whole map; the unusable image is skipped and everything else still draws \[Google Maps only].
* The MapsIndoors world state (base-map building opacity and POI/road labels) is now applied on load when the map opens already zoomed in past the indoor transition level, instead of only after the level is next crossed by a camera movement \[Mapbox only].

### \[Unreleased]

#### Changed

* `MPMapControl.cameraPosition` and `mapsIndoorsZoom` must now be accessed on the main thread. The internal `DispatchQueue.main.sync` fallback that previously rescued background-thread reads (a latent deadlock risk) has been removed; an off-main read now logs an error and returns the current (possibly momentarily stale) value. Access these properties on the main thread (for example inside `await MainActor.run { … }`).

### \[4.18.0] 2026-06-30

#### Changed

* Raised the minimum requirements to iOS 16 and Xcode 26 (previously iOS 15 and Xcode 16).
* Google routing now uses the Google Routes API, falling back to the legacy Directions and Distance Matrix APIs when the Routes API is unavailable. This restores routing to and from outside a venue for projects that cannot enable the legacy Google APIs.

### \[4.17.3] 2026-06-17

#### Fixed

* Updates made in the CMS to location data — most visibly polygon geometry and 3D extrusion heights — are now reflected on subsequent loads and across app restarts, instead of remaining stuck on previously cached data.

### \[4.17.2] 2026-06-12

#### Fixed

* 2D models on display rules now appear again when viewing solutions on Mapbox \[Mapbox only].
* Polygons now layer correctly again on Mapbox: smaller rooms render in front of larger building outlines, and overlapping polygons keep a stable z-order across renders \[Mapbox only].

### \[4.17.1] 2026-06-10

#### Fixed

* Routes no longer disappear when changing legs, and automatic floor detection no longer overrides the floor pinned for an active route.
* `mapPadding` is now applied to the camera target when fitting a route and when detecting the current venue and building, on both Google Maps and Mapbox.
* Tapping the map now selects the room under the tap point instead of an occasionally adjacent room, which was most noticeable when zoomed out \[Mapbox].
* The Mapbox logo no longer overlaps the MapsPeople logo \[Mapbox only].

### \[4.17.0] 2026-05-12

#### Added

* Added `MPLanguageConfiguration` to allow configuring locale-tag handling. Set via `MILanguage.configuration` to control BCP-47 normalization, strict-mode language rejection, and CJK font fallback. `setLanguage` now returns a `Bool` indicating whether the requested language was accepted.
* Added Chinese (Simplified and Traditional) locale strings throughout the SDK. Bare `zh` locale tags are now cross-matched with `zh-Hans` and `zh-Hant` when resolving available languages.

#### Fixed

* 3D buildings now render correctly on the first launch after a fresh install.
* Floor selector now correctly hides when the camera moves outside the current venue's bounds. `hideFloorSelector` is also now respected when set before the floor selector view has been created.
* Setting `showMapboxMapMarkers` or `showMapboxRoadLabels` to `nil` on `MPMapConfig` no longer forces those Mapbox style properties to `false`. A `nil` value now leaves Mapbox's own defaults in place, aligning with Android behavior \[Mapbox only].
* Fixed race conditions in the Mapbox renderer that could cause crashes or missing map content under concurrent access.
* Fixed an edge case where the previous Custom Location Data Source floor-filter fix (4.16.5) caused outdoor entities such as venue markers and building outlines to stop rendering correctly. Custom data source POIs with an explicit floor index now stay on their designated floor without affecting other outdoor entities.

#### Changed

* Building selection now uses actual building and floor polygon geometry instead of bounding-box distances. Camera containment within a polygon takes precedence over proximity, and a floor polygon match beats a building polygon match, giving deterministic results when buildings overlap.

### \[4.16.5] 2026-05-07

#### Fixed

* Building outline no longer fails to update visually when the selected building changes.
* Fixed crashes occurring off the main thread or when the Mapbox style has been torn down.
* Fixed floor selector not updating the map and POIs appearing on every floor after a floor change.
* Custom Location Data Source POIs no longer appear on every floor when a floor index filter is active.
* Exterior routes on Mapbox now include complete step data, fixing missing navigation instructions for routes that start or end outside a venue.
* Mapbox map markers are now hidden by default when in indoor view, aligning behavior with Android. Road labels are shown by default before the indoor transition level when the flag is unset.

### \[4.16.4] 2026-04-30

#### Fixed

* Fixed a crash on Mapbox caused by a concurrency race in the renderer when a new render was triggered before the previous one had finished (`swift_unknownObjectRelease` in `MapBoxProvider.setViewModels`)
* Fixed floor selector becoming unresponsive after the camera moved to a different building
* Fixed buildings not being rendered when the camera moves between buildings
* Fixed a crash when decoding location data containing a coordinate array with fewer than two elements
* Fixed a crash when loading solutions with malformed 3D settings data

### \[4.16.3] 2026-04-28

#### Changed

* Reduced excessive logging from Mapbox Maps
* Improved consistency for 3D structures and indoor visibility

#### Fixed

* Fixed hidden CMS markers appearing in SDK-rendered maps
* Fixed a crash when loading large solutions
* Fixed applying the default floor defined in the CMS correctly
* Fixed `DisplayRules` behavior
* Fixed intermittent marker interactivity issues

### \[4.16.2] 2026-04-14

#### Fixed

* Elevator/stairs routing instructions — MPHighway reference equality always returned false, causing floor connector steps to show "Continue straight ahead"
* Floor selector hidden state not preserved
* Polygon opacity — display rule opacity properties were ignored for polygon rendering
* Main thread crash — floor change actions not dispatched to main thread

#### Changed

* Rendering performance on Mapbox Maps improved
* Reduced MPDisplayRule memory footprint
* Mapbox Maps SDK updated to 11.18.2

### \[4.16.1] 2026-02-26

#### Fixed

* Ensure `goTo(entity:)` will show floor selector correctly even when used during initial map positioning.
* Floor selector will again respect hidden state.
* Show Mapbox attribution button in correct position.
* Better description about what happens when returning `true` from `didTap` methods in the MapControl delegate.
* Removed potential memory leak in Google Maps Route Renderer.

### \[4.16.0] 2026-01-29

#### Fixed

* Fixed issue with loading solutions containing many venues (100+) where thread explosion could cause loading to hang.
* Fixed floor selector visibility logic and ensured view updates on floor changes.
* Fixed 2D Models potentially being displayed incorrectly when the same image was used for multiple 2D Models of differing sizes.
* Fixed issue where rendering could freeze after calling `goTo(entity:)` on Google Maps.
* Fixed potential deadlock on iOS 15.
* Fixed custom Location Data Sources so they actually can inject additional Locations in the loaded MapsIndoors data.
* Removed a number of potential sources of crashes or hangs in the internal MICommon component.

#### Changed

* Decreased loading times by 20% and 65% respectively, compared to 4.15.7 and 4.10.0. This is the most notable on large MapsIndoors solutions.
* Improved batch loading of venues to prevent thread explosion with large solutions.
* Updated the Mapbox Maps dependency to 11.18.0

### \[4.15.7] 2026-01-26

#### Added

* Added `func squaredDistanceToClosestEdge(_ coordinate: CLLocationCoordinate2D) -> Double` and `func squaredDistanceToClosestEdge(_ point: MPPoint) -> Double` to `MPPolygonGeometry` and `MPMultiPolygonGeometry`.

### \[4.15.6] 2025-11-18

#### Changed

* `MPMapConfig.showMapMarkers` now also affects transit labels on Mapbox

#### Fixed

* Icons on the map are now less likely to appear blurry as we have implemented a more adaptive down-scaling method.
* Reduced risk of crashes when using Google Maps by improved nullability checks.
* Reduced risk of a crash when MapsIndoors internally refreshes the network session.

### \[4.15.2] to \[4.15.5] 2025-10-15 to 2025-10-31

#### Fixed

* Fixed the MapsIndoorsCodable Swift package, which is used to support the MapsIndoors Flutter and React Native SDKs.

### \[4.15.1] 2025-10-09

#### Added

* Added `func getDefaultVenue() async -> MPVenue?` on the `MPMapsIndoors.shared` instance.
* Added expanded support for property-based searching for locations, using `queryProperties` property on `MPQuery`. See reference documentation for more details.

#### Fixed

* Fixed issue with the 'blue dot' not reliably appearing/disppearing for Mapbox users.

{% include "../../../.gitbook/includes/version-4.14.0-is-the-last-....md" %}

### \[4.14.0] 2025-09-16

#### Added

* Added `additionalDetails` to `MPLocation` which provides a list of additional Location details that can contain a detailed object for email, text, phone, url and opening hours.
* Support for having sub-categories
  * Use the new `childKeys` on `MPCategory` to get the list of sub-category keys.

#### Fixed

* The line drawn for directions on a Mapbox Map could in rare cases appear jagged or disconnected. It is now always draws as a connected line.

#### Changed

* Updated the Mapbox Maps dependency to 11.13.5

### \[4.13.2] 2025-08-06

#### Fixed

* Fixed problem where the initial state of the map when initializing `MPMapControl` would sometimes be incorrect, until the camera is moved.

### \[4.13.0] 2025-08-01

#### Fixed

* Improved the rendering performance.
* Fixed issue with a tendency for memory usage to spike, when changing many display rule values.
* Fixed issue where previously applied map behaviors on MapControl would be wrongfully retained and applied.
* Fixed issue with the default floor of buildings not being respected.
* Corrected the detection of current venue and building. A venue or building could wrongly be deselected, if a user zoomed far in. Another derived issue from this, was the floor selector would disappear.

### \[4.12.3] 2025-07-22

#### Changed

* Updated the Mapbox dependency to 11.13.3 - to address signature validation issues

### \[4.12.2] 2025-07-09

#### Fixed

* Loading will no longer halt when loading a MapsIndoors Solution with many Venues.
* When setting the default Floor of a Building set in the CMS, it is now respected.
* Directions involving external parts (from Google Maps or Mapbox) now work properly in all cases.

#### Changed

* `didChange(selectedLocation:)` on `MPMapControlDelegate` is now sent even if the selected Location is the already selected Location.
* Updated Mapbox Maps to 11.13.0

### \[4.12.1] 2025-06-19

#### Fixed

* Loading will no longer halt when loading a MapsIndoors Solution with many Venues.

#### Changed

* Updated Mapbox Maps to 11.12.0
* Updated Google Maps to 9.4.0

### \[4.11.0] 2025-05-09

#### Fixed

* The `bounds` property of an `MPFilter` set on `MPMapControl` did not work as intended. Locations outside the bounds are now filtered away, and not shown.
* Improved marker rendering consistency on Google Maps.

#### Added

* Elevated 2D Models. 2D Models that are placed on Extrusions, will now be raised to be placed on top Mapbox feature \[Mapbox only]
* Clip Layer. Extruded buildings and Trees from the MapBox standard style can now be removed, when inside venue's geometry. Does not remove landmarks consistently, will be solved with a future version of Mapbox. Requires a module enabled. Contact MapsPeople to have it enabled \[Mapbox only]

### \[4.10.0] 2025-05-01

#### Fixed

* Rendering issue where closely adjacent icons may "flicker" when the camera moves.
* Issue where some routes would be incorrect, if the route was calculated while offline.
* Improved general stability.

#### Changed

* Bumped minimum required iOS version to 15.6.
* Routes computed while offline, can no longer perform line-of-sight optimizations. Therefore the route polyline now follows the underlying graph geometry exactly.

### \[4.9.7] 2025-04-01

#### Fixed

* Fixed internal parsing of objects for cross-platform compatibility

### \[4.9.6] 2025-03-24

#### Fixed

* Issue where the location's selected state would not always be reflected for "old style" selection (i.e. `MPSolutionConfig/newSelection = false`).
* Improved stability of the Google Map Provider by removing a number of threading related crashes.

### \[4.9.5] 2025-03-05

#### Fixed

* Removed potential race conditions when starting up MapsIndoors with Mapbox 11, that could cause some of the MapsIndoors data to be displayed incorrectly, e.g. a route using the `MPDirectionsRenderer`.

#### Changed

* Align the default value for the `iconVisible` property of the `selectionHighlight` DisplayRule (the old style selection) with Android to get predictable results across the platforms.

### \[4.9.4] 2025-02-19

#### Fixed

* Resolved an internal memory issue in `MPMapControl` that would cause memory to build up if creating multiple instances of it, eventually leading to app being terminated by iOS.

### \[4.9.3] 2025-02-14

#### Fixed

* Resolved a number of internal memory issues, potentially causing leaks and crashes over time.
* Fixed issue with offline caching not working as intended.
* Fixed issue with large memory usage for solutions with many 2D models.

#### Changed

* Updated Mapbox to 11.9.1

### \[4.9.2] 2025-01-29

#### Fixed

* MapsIndoors can again show the map without network connectivity, as long as the MapsIndoors data has been downloaded in a previous session.

### \[4.9.1] 2025-01-21

#### Fixed

* Fixed missing camera behavior when using `setHighlight` methods on `MPMapControl`.
* Fixed issue with `maxZoom` on the behavior not being respected when selecting a location using `select(location: MPLocation?, behavior: MPSelectionBehavior)` on `MPMapControl`.

### \[4.9.0] 2025-01-14

#### Fixed

* Issue with 2D models not scaling correctly, resulting in images overflowing their intended geometry.
* Issue with the map not updating automatically, to correctly reflect changes when multiple display rules are mutated quickly.

#### Added

* Added interface for querying the MapsIndoors Distance Matrix. Use the new method `distanceMatrix` on `MPDirectionsService`, with required parameters to find the estimated distance and travel time between a set of origin and destination points. This only works within singular MapsIndoors venues with a navigation graph.
* Added `automatedZoomLimit` to `MPSolutionConfig`. If set, this decides the limits for how far default camera movements made by the SDK can zoom in. E.g. if set to 18, selecting POIs on the map, no longer zooms the camera any further than 18. It is still possible to zoom further in manually.
* Added `maxZoom` property to `MPMapBehavior`, `MPFilterBehavior`, `MPSelectionBehavior` and `MPHighlightBehavior` - used to configure the expected behavior of various MapControl features. The `maxZoom` properties defaults to `Double.nan`, and will be ignored if `nan`.

### \[4.8.3] 2025-01-08

#### Fixed

* Fixed momentary excessive memory usage, sometimes experienced on maps with many 2D models.
* Fixed problem with 2D models not being clickable on Mapbox.
* Corrected positional alignment of the Mapbox and Mapspeople attributions.

#### Added

* Added `useMapsIndoorsStyle(value: Bool)` to MPMapConfig for Mapbox users. The value defaults to `true`, but if set to `false` then MapsIndoors will not attempt to apply the default MapsIndoors style to the Mapbox map. This enables you to use any Mapbox style with MapsIndoors.

### \[4.8.1] 2024-12-20

#### Fixed

* Fixed bug where 2D models could sometimes be shown with the wrong dimensions, across certain zoom levels on Mapbox.
* Fixed bug where the tiles would flash on Google Maps, when any location was selected.
* Fixed memory leaks affecting instances of `MPMapControl`, `MPMapboxProvider` and `MPDisplayRule`.
* Fixed crashes, prone to happen when loading different MapsIndoors solutions in rapid succession.

### \[4.8.0] 2024-12-03

#### Changed

* Improved ability to handle large solutions with many buildings and locations while using less memory.
* Improved performance of loading solutions. Depending on the size and complexity of the solution, the loading time can be reduced by between 10% and 50%.
* (MapsIndoorsMapbox only) Rendering of maps with many items are now more performant, both in terms of memory usage and speed, giving a smoother user experience.

### \[4.7.0] 2024-11-25

#### Added

* `labelStylePosition` added to DisplayRules. With this attribute it is possible to decide where the label is placed in relation to the icon. Possible values are defined in `MPLabelPosition` as `.right`, `.left`, `.top` and `.bottom`. Prior to this labels have been shown to the right of the icon (corresponding to `MPLabelPosition.right`); the new default is `MPLabelPosition.bottom` to align across all MapsIndoors platforms, as the label positioning can now be set oin the MapsIndoors CMS.

#### Changed

* New default positioning of labels relative to the icon is `MPLabelPosition.bottom`. If you want to keep the previous default of `MPLabelPosition.right` you can place the following line in your code after loading the MapsIndoors data with `MPMapsIndoors.shared.load(apiKey:)`: `MPMapsIndoors.shared.displayRuleFor(displayRuleType: .main).labelStylePosition = .right`.

### \[4.6.3] 2024-11-15

#### Fixed

* `LatLngBoundsConverter` had gone missing from MapsIndoorsGoogleMaps. It has been found and put in its proper place.
* Removed a potential crash affecting the React Native module and Flutter plugin on iOS when using a custom floor selector.

#### Changed

* Updated to Mapbox Maps 11.7.0

### \[4.6.2] 2024-10-30

#### Fixed

* A segmentation fault, likely to happen during loading of a solution.

### \[4.6.1] 2024-10-15

#### Fixed

* The MapsIndoorsGoogleMaps CocoaPod now correctly specifies Google Maps as a static framework dependency.

### \[4.6.0] 2024-10-04

#### Added

* Distribution via Swift Package Manager in addition to CocoaPods. Read [how to install the Swift Package](https://docs.mapsindoors.com/sdks-and-frameworks/ios/getting-started/create-a-new-project).

#### Changed

* When installing MapsIndoors via CocoaPods the `post_install` modification is no longer needed, so that should be removed.
* Updated to Mapbox Maps 11.6.0

#### Fixed

* The default floor selector receives fewer callbacks fo when to hide and show.
* A rare issue of `MPMapsIndoors.share.load()` not returning or throwing an error.
* Applying a MapsIndoors map style would not work – until now.

### \[4.5.15] 2024-09-11

#### Fixed

* Tiles will update correctly on floor changes.

### \[4.5.14] 2024-09-11

#### Fixed

* Routes now tell correct distance and duration instead of 0.
* Initial rendering of the map now happens consistently, as does showing initial floor selector.

### \[4.5.13] 2024-08-29

#### Fixed

* Custom Floor Selectors are now properly informed about when to hide.
* Removed many unnecessary map redraws.

#### Changed

* Changes to Display Rule properties are now applied to the map without needing to call `refresh()` explicitly.

### \[4.5.12] 2024-08-20

#### Fixed

* Flickering renders at high zoom levels when using Mapbox Maps is now gone.
* Some camera events would not always be sent when using Mapbox 11; they do now.

#### Changed

* Updated to Mapbox 10.18.2 and 11.5.2.

### \[4.5.11] 2024-08-01

#### Fixed

* Fixed issue where MapsIndoors modules would not be reflected correctly on the map, when loading different solutions with the same `MPMapControl` instance.

### \[4.5.10] 2024-07-30

#### Fixed

* Fixed issue where no MapsIndoors content may not appear on the Mapbox (v11) map.
* Fixed issue with localized strings used by `MPDirectionsRenderer` would not work as intended.
  * You can localize the text appearing in the route markers by providing localized strings in your application, for the following keys:
    * `"miDirectionsEnter"`
    * `"miDirectionsExit"`
    * `"miDirectionsPark"`
    * `"miDirectionsLevel"`
    * `"miDirectionsNext"`

### \[4.5.9] 2024-07-25

#### Fixed

* Improved rendering performance slightly, both on Google Maps and Mapbox (v11).
* Issue with with Mapbox console logs indicating missing images.
* Crash caused by rapid mutation of any given location's position.

### \[4.5.8] 2024-07-08

#### Fixed

* Issue with viewport calculation, sometimes leading to map content disappearing despite being in view (Only affects Mapbox v10 users).
* Issue with the selected location on `MPMapControl` would not always be reflected on the map, unless `refresh()` was invoked manually.

### \[4.5.7] 2024-06-21

#### Fixed

* Issue with camera position changes would not reliably trigger an update of the drawn map content. Only affects Mapbox v11 users.

### \[4.5.6] 2024-06-20

#### Fixed

* Issue with the set transition level not being respected on the MapsIndoors tiles when using `MPMapConfig.setMapsIndoorsTransitionLevel(zoom: ...)`. Only affects Mapbox v11 users.

### \[4.5.5] 2024-06-14

#### Fixed

* Improved the consistency in the map's rendered state - whereas before, some camera movement would be needed to show the correct map state.

### \[4.5.4] 2024-06-13

#### Fixed

* Potential crash when showing a map multiple times with new `MPMapControl` instances.

### \[4.5.3] 2024-06-12

#### Added

* `onLegSelected(legIndex: Int)` method to the `MPDirectionsRendererDelegate`
* `setShowMapMarkers(show: Bool)` and `setShowRoadLabels(show: Bool)` to `MPMapConfig` for Mapbox v11 users. Use these handles to toggle Mapbox POI and road labels.

#### Fixed

* Retention cycle between instances of `MPMapControl` and the underlying Mapbox or Google Maps view instance, causing significant memory leaks.
* Problem with changing floor, while having a route shown by the directions renderer.

#### Changes

* Due to the fixed memory retention cycle issue mentioned above, it is now advisable to retain a strong reference to both the map view (Google or Mapbox) and `MPMapControl` instacnce, while they are relevant in your code.

### \[4.5.2] 2024-06-11

#### Fixed

* Label styling is now respected, both on Google Maps and Mapbox, including the `labelMaxWidth` on display rules.
* Offline directions queries not working reliably.

#### Changes

* The `labelMaxWidth` display rule property is interpreted as a measure of max allowed characters per line on Mapbox - but remains a measure of max screen points per line on Google Maps.
* Added podspec dependency on MapKit - no effects for users.

### \[4.5.1] 2024-06-06

#### Fixed

* The rendered route will now be animated when calling `MPDirectionsRenderer/render()` if `MPDirectionsRenderer/animationDuration` is different from 0.

### \[4.5.0] 2024-05-30

#### Added

* Support for Mapbox v11
  * Going forward, the MapsIndoors iOS SDK is distributed in both Mapbox v10 and v11 compatible versions, and the following CocoaPods may be used:
    * `pod MapsIndoorsMapbox, '~> 4.5'`
    * `pod MapsIndoorsMapbox11, '~> 4.5'`
    * `pod MapsIndoorsGoogleMaps, '~> 4.5'`
  * Minimum version of Mapbox is 11.4.0.
  * Added `setMapsIndoorsTransitionLevel(zoom: Int)` on `MPMapConfig` for users of the `MapsIndoorsMapbox11` pod.
  * No breaking changes on the MapsIndoors interface - however, the move from Mapbox v10 to v11 requires some level of code migration in your application. Refer to Mapbox's [migration documentation](https://docs.mapbox.com/ios/maps/guides/migrate-to-v11/) on the matter.

### \[4.4.1] 2024-05-30

#### Fixed

* Improved entry point selection when routing between MapsIndoors Venues and the external world.
* Bug where the floor selector would not function as intended on buildings without a floor index 0.
* Issue where the `MPDirectionsRenderer` would not adjust the camera and selected floor, according to the currently selected route leg.
* Issue with `buildingSelectionMode` and `floorSelectionMode` properties on MapControl not being respected.

### \[4.4.0] 2024-05-27

#### Added

* Support for Multi-stop navigation
  * `MPDirectionsQuery` now has properties `stops` and `stopsPoints`, where you may set any number of stop points, your route query should visit between the origin and destination.
  * `MPDirectionsQuery` also has a new property `optimizeRoute`, which if `true` will organize the provided stop points along the route in the most optimal order, in terms of travel time. If `false` the provided stop points will be visited in the declared order.
  * `MPDirectionsRenderer` has a new property `defaultRouteStopIcon: MPRouteStopIconProvider`, which may be overwritten with your own implementation.
  * Added `MPRouteStopIconConfig` which is a default implemenation of `MPRouteStopIconProvider`. You may reuse this, and alter some visual aspects: `MPRouteStopIconConfig(numbered: Bool, label: String?, color: UIColor)`, which can show a number within the pin indicating the stop index, or a label underneath the pin, and define the color of the pin.

### \[4.3.13] 2024-05-14

#### Added

* Added Graphic Label support (Mapbox only)

#### Fixed

* Bug where icons with a badge applied (either due to display rule badging or LiveData) would cause the icon to be flipped.
* Issue with LiveData not working on certain solutions.

### \[4.3.12] 2024-05-07

#### Fixed

* Issue with wrongfully calculated map viewport, when using a Mapbox view which does not occupy the entire screen space.
* Issue where the selected building could rapidly change between `nil` and the actual current building, when moving the camera.

### \[4.3.11] 2024-05-03

#### Fixed

* Large memory usage on certain customer solutions with 2D models, which was introduced in 4.3.10
* The route polyline not being completely removed when calling `clear()` on the `MPDirectionsRenderer` instance, on Mapbox.

### \[4.3.10] 2024-04-30

#### Added

* Added `MPCameraViewFitMode.none` option to have the camera not change position, rotation and zoom when rendering a new route.

#### Fixed

* Invalid keys in Privacy Manifest.
* When using Selective Venue Loading, too much data about buildings would be loaded. Now only the data for buildings in the selected venues is loaded.
* A number of potential crashes removed.

#### Changed

* Updated to Google Maps 8.4.0 which in turn raises the minimum required iOS version to iOS 14.

### \[4.3.9] 2024-04-17

#### Added

* Ability to disable the automatic selection of Buildings and/or Floors when moving the map around. Use `MPMapControl.buildingSelectionMode` and `MPMapControl.floorSelectionMode` to control the behavior.
* Ability to toggle rendering of map features on and off. Use `MPMapControl.hiddenFeatures` to control what should be visible on your map.
* The MapsIndoors SDK now includes a Privacy Manifest as described by Apple in [Upcoming third-party SDK requirements](https://developer.apple.com/support/third-party-SDK-requirements).
* Each XCFramework in the MapsIndoors SDK is now signed so you can be sure it originates from MapsPeople.

#### Fixed

* The `MPSelectionBehavior.zoomToFit` is now properly respected.
* The built-in Floor Selector would sometimes not update to show the correct floor. It does now.

#### Changed

* Rendering order of 3D Extruded Walls (only Mapbox) has changed slightly so outlines from neighboring rooms do not show through the walls.
* Updated to Mapbox 10.17.0.

### \[4.3.8] 2024-03-25

#### Fixed

* Fixed issue with `locationsWith(externalIds:)` not reliably returning locations.
* Applying User Roles would not always be respected.

#### Changed

* Changed tap behavior on rendered map features. Now only visible features are tappable, whereas before invisible geometries could be tapped.

### \[4.3.7] 2024-03-21

#### Fixed

* Crash in `locationsWith(externalIds:)` removed.

### \[4.3.6] 2024-03-20

#### Fixed

* Search with MPQuery now respects all properties again.
* Plugged a number of major memory leaks.

### \[4.3.5] 2024-03-07

#### Changed

* Updated to Mapbox 10.16.4
* No longer depends on MapboxDirections Cocoapod.

#### Fixed

* Significantly reduced risk of race conditions during SDK load, which would make MapsIndoors appear as not loading at all.
* An issue where polygon geometries are not clickable under certain circumstances.

### \[4.3.4] 2024-03-05

Retracted due to build issues. Replaced by 4.3.5.

### \[4.3.3] 2024-02-23

#### Fixed

* A Location would not be selectable if the icon is not visible.
* Label behavior on Mapbox when there is no icon, and only a label (the label will center on the anchor point).

### \[4.3.2] 2024-02-14

#### Fixed

* Issue where some polygons would not render, using Google Maps.
* The `selectable` property on locations would not always be respected.

#### Added

* `locationSettings` property on `MPLocation`, `MPType` and `MPSolutionConfig`.

### \[4.3.1] 2024-02-13

#### Fixed

* Extended zoom for Mapbox is now properly applied.
* Icons for some map solutions are now crisper.

#### Changed

* The compass on Mapbox is no longer hidden by the SDK, so the app will have to do that.
* Selection of locations now behaves as on Android and Web.

### \[4.3.0] 2024-02-02

#### Changed

* Due to the introduction of the new `selected` display rule, there has been a behavior change in the default visualization of selected locations. The old behavior can be re-enabled by `MPMapsIndoors.shared.solution?.config.newSelection = false`. Or the new selection display rule may be retrieved and altered using `MPMapsIndoors.shared.displayRuleFor(displayRuleType: .selection)`.

#### Added

* Two new Display Rule Types: `highlight` and `selected`. With these Display Rules it is possible to define how Locations should look when selected or highlighted.
* The `highlight` Display Rule contains a number of `badge` properties that can be used to define the badge that will be shown when using this Display Rule.
* A new `MPHighlightBehavior` that determines how the result of applying a highlight should be displayed on the map.
* `setHighlight(filter:behavior:)` and `setHighlight(locations:behavior:)` to highlight Locations on the map, making use of the new `highlight` Display Rule type.
* Support for two new types of labels: Text and Flat! (only Mapbox).
* Added new `labelStyle` section to Display Rules where you can style (only Mapbox):
  * `labelType`: Label type displayed on the map, either Text or Flat
  * `labelStyleTextSize`: Controls the size of the label
  * `labelStyleTextColor`: Controls the color of the label
  * `labelStyleTextOpacity`: Controls the opacity of the label
  * `labelStyleHaloColor`: Controls the color of the halo effect around the label
  * `labelStyleHaloWidth`: Width of the halo effect around the label
  * `labelStyleHaloBlur`: Controls the blur effect of the halo effect
  * `labelStyleBearing`: Only applicable when Flat Label type is selected. Controls bearing of the Flat Label
* Selective Venue Loading. If your Solution contains many Venues it is now possible to only load a subset of Venues, using e.g. `load(apiKey:venueIds:)`, or changing the set of loaded Venues with `venuesToSync`, `addVenuesToSync(venueIds:)` and `removeVenuesToSync(venueIds:)`.
* It is now possible to programmatically override the Display Rule for floors, buildings and venues, to show them with e.g. a colored polygon.

#### Fixed

* `MPDirectionsService.routingWith(query:)` no longer returns a `nil`-route, instead throwing an error.
* `MPMapsIndoors.shared.locationsWith(externalIds:)` no longer returns an empty result if called immediately after loading MapsIndoors.

### \[4.2.14] 2024-01-31

#### Fixed

* Fixed a bug that could lead to either no route or a crash when used from Flutter or React Native.

### \[4.2.13] 2023-12-19

#### Added

* `excludeWayTypes` added to `MPDirectionsQuery`. This allows for excluding certain `MPHighWay` types from a route query, to ensure the way type is not part of the returned route. This differs from `avoidWayTypes`, which discourages certain way types.

#### Fixed

* Fixed case where the blue dot could be rendered below tiles, on Mapbox.
* Fixed route start/end marker sizing.

### \[4.2.12] 2023-12-07

#### Fixed

* Improved directions rendering camera behavior. The map view's safeAreaInsets are now respected when padding is applied, and camera movements are performed.

### \[4.2.11] 2023-12-06

#### Changed

* Default logging level is changed to `info` from `error`. This does not produce much more logging – it only allows the iOS SDK version to be output on startup.

#### Fixed

* Fixed potential crash when (un)subscribing to Live Data topics.
* Fixed issue where details about a route using transit did not show.
* Fixed issue where some icons would be shown too large.
* `MPMapControlDelegate.didTap(coordinate:)` is now called with correct latitude and longitude for tapped point.
* The Directions Renderer no longer shows remains of the previous route leg.

### \[4.2.10] 2023-11-23

#### Fixed

* Fixed potential race condition, which could result in missing tiles until the floor index is changed.

### \[4.2.9] 2023-11-22

#### Fixed

* Fixed missing or slow loading 2D models, and improved general performance and stability of 2D models usage (most notably on Google Maps).
* Fixed issue with missing or simplified route geometry.
* Fixed potential race condition that would result in a map with MapsIndoors tiles, but otherwise no MapsIndoors content showing.

### \[4.2.8] 2023-11-10

#### Added

* Property `mapsIndoorsZoom` added to `MPMapControl`. This exposes the zoom level MapsIndoors is working with to resolve e.g. `zoomFrom` and `zoomTo` in Display Rules.
* Property `logLevel` added to `MPLog` to allow changing the amount of logs from MapsIndoors. The default log level has been changed from `debug` to `error` resulting in many fewer log messages from MapsIndoors.

#### Fixed

* In rare cases Google Maps would show the default red markers instead of MapsIndoors icons for Locations. This is no longer the case.

#### Changed

* When Locations with large and small areas are close together MapsIndoors now prioritizes the smaller Location when user tap the map.
* MapsIndoors XCFrameworks are now built with Xcode 15.

### \[4.2.7] 2023-10-23

#### Fixed

* Reduced the number of network calls leading to better performance in many cases.
* `MPDirectionsRenderer` now works actually fits the route according to `fitMode` on Google Maps.
* The default floor selector would sometimes miss detecting a floor change. No more of that.

### \[4.2.6] 2023-10-09

#### Fixed

* Map rendering with Mapbox is no longer crashing after short usage.
* LiveData is now always active, even for visibly small areas.
* Labels and icons no longer risk being shown overlapped on a Mapbox map.
* 2D and 3D Models are now visible when extruded walls are shown.
* Routes between MapsIndoors Venues or from outside to inside a Venue can now be generated when using Mapbox.

#### Changed

* `setMapLabelFont` now has optional parameters with default values (only usable from Swift).
* Updated Mapbox version from 10.15.0 to 10.16.1.

### \[4.2.5] 2023-09-22

#### Added

* Ability to render an entire floor geometry (only when data is available).
* Property `showLegLabel` to `MPDirectionsRenderer`.

#### Changed

* The building outline styling is now controlled by a display rule configurable in the CMS - the default selected building outline has therefore changed from pink-ish to blue. If you have previously made steps to programmatically modify the building outline display rule in your application, your changes are still applied and respected.

#### Fixed

* Issue where some positional LiveData updates would not be reflected, when using the convenient interface `enableLiveData(...)` on `MPMapControl`.
* Crash happening when attempting to query a route with `try await MPMapsIndoors.shared.directionsService.routingWith(...)` from Swift.
* Small UI issue where the default floor selector's scoll bar could flash.
* Issue with north aligned camera movement not always being respected.

### \[4.2.4] 2023-08-31

#### Added

* Set user roles async/await with `MPMapsIndoors.shared.apply(userRoles: [MPUserRole])`

#### Fixed

* Building selection logic is now run when `MapControl` is instantiated - previously the camera would need to move to do this initially
* Positional LiveData POIs are now rendered when their LiveData provided position is inside the viewport, but their original position is outside the viewport
* Blue dot rendering issue where it would rotate with the camera
* Map padding issue with Google Maps
* The optional callback function on `enableLiveData(domain: String, listener: ((MPLiveUpdate) -> Void)?)` is now invoked when updates of the subscribed domain are received
* Potentially incorrect routing instruction strings
* Issue with Google Maps where two or more buildings may be highlighted simultaneously
* Issue with Google Maps where default marker (red pin) may be shown on POIs
* Issue with Google Maps where the `MPCameraViewFitMode` was not always respected
* Updated Mapbox version from 10.14.0 to 10.15.0

### \[4.2.2] 2023-08-09[​](https://docs.mapsindoors.com/changelogs/ios#422-2023-08-09) <a href="#id-422-2023-08-09" id="id-422-2023-08-09"></a>

#### Added[​](https://docs.mapsindoors.com/changelogs/ios#added) <a href="#added" id="added"></a>

* Routes between MapsIndoors venues now have descriptions in the currnet language.
* DisplayRules now supports unlimited zoom levels. The feature will be available in the MapsIndoors CMS soon.
* `MPSelectionBehavior` now has the `zoomToFit` property.

#### Fixed[​](https://docs.mapsindoors.com/changelogs/ios#fixed) <a href="#fixed" id="fixed"></a>

* Setting the `icon` property of a DisplayRule now works as expected.
* Fixed an issue with map items not showing immediately, only when map was moved slightly (Google Maps).
* Fixed an issue that would cause MapsIndoors tiles to disappear when moving the map (Mapbox Maps).
* The rendered route is now shown above polygons, e.g. for Locations (Google Maps).
* Fixed an issue that could cause multiple buildings to have an outline (Google Maps).
* The button at the end of a rendered route leg is now clickable.
* 2D Models will no longer be at risk of being obstructed by Location polygons (Mapbox Maps).
* Corrected rendering of Live Data Occupancy badges.

### \[4.2.1] 2023-06-29[​](https://docs.mapsindoors.com/changelogs/ios#421-2023-06-29) <a href="#id-421-2023-06-29" id="id-421-2023-06-29"></a>

#### Fixed[​](https://docs.mapsindoors.com/changelogs/ios#fixed-1) <a href="#fixed-1" id="fixed-1"></a>

* Rendering related crash when using Mapbox

### \[4.2.0] 2023-06-29[​](https://docs.mapsindoors.com/changelogs/ios#420-2023-06-29) <a href="#id-420-2023-06-29" id="id-420-2023-06-29"></a>

#### Added[​](https://docs.mapsindoors.com/changelogs/ios#added-1) <a href="#added-1" id="added-1"></a>

* Support for 3D models on Mapbox **(beta feature)**

#### Fixed[​](https://docs.mapsindoors.com/changelogs/ios#fixed-2) <a href="#fixed-2" id="fixed-2"></a>

* Loading performance improved
* Loading bug fixed where the SDK would fail to load if any url resource returned >400 http codes
* Rendering issue with flashing polygons in Mapbox
* Rendering issue with wrong polygon ordering in Mapbox
* Building selection logic bug where it was undetermined which building in view was selected - it is now the center most building
* Improved MapsIndoors POI rendering with Google Maps
* Improved overall rendering performance with Mapbox
* Upgraded Mapbox version to 10.14.0
* Fixed missing “next leg”-behavior when tapping the end marker of a route leg
* Fixed issue with wrong rendering of badged icons, when using the default LiveData handling

### \[4.1.4] 2023-06-23[​](https://docs.mapsindoors.com/changelogs/ios#414-2023-06-23) <a href="#id-414-2023-06-23" id="id-414-2023-06-23"></a>

#### Added[​](https://docs.mapsindoors.com/changelogs/ios#added-2) <a href="#added-2" id="added-2"></a>

* Support for external location data sources using `register()` has been restored.

### \[4.1.3] 2023-06-07[​](https://docs.mapsindoors.com/changelogs/ios#413-2023-06-07) <a href="#id-413-2023-06-07" id="id-413-2023-06-07"></a>

#### Fixed[​](https://docs.mapsindoors.com/changelogs/ios#fixed-3) <a href="#fixed-3" id="fixed-3"></a>

* The `haloWidth` parameter of `setMapLabelFont()` now renders on Google Maps as well.
* The `polygonStrokeWidth` property of a DisplayRule is now being respected.
* The info window on Google Maps is shown at the correct position.

### \[4.1.2] 2023-06-01[​](https://docs.mapsindoors.com/changelogs/ios#412-2023-06-01) <a href="#id-412-2023-06-01" id="id-412-2023-06-01"></a>

#### Added[​](https://docs.mapsindoors.com/changelogs/ios#added-3) <a href="#added-3" id="added-3"></a>

* `MPMapControlDelegate` has been enhanced to enable listening to camera movements.

#### Fixed[​](https://docs.mapsindoors.com/changelogs/ios#fixed-4) <a href="#fixed-4" id="fixed-4"></a>

* The `iconSize` property of a DisplayRule is now being respected, so icons show up with the intended size.
* `MPCustomFloorSelector` has been rewired, allowing users to personalize the floor selection.
* Map padding is now available for Mapbox, allowing users to adjust the spacing around the map.
* The background color and solid color of a rendered route can now be customized.
* The halo effect on labels is now available for use, enhancing the visual appearance of labels.
* `MPMapControl.setFilter()` no longer crashes.

### \[4.1.1] 2023-05-23[​](https://docs.mapsindoors.com/changelogs/ios#411-2023-05-23) <a href="#id-411-2023-05-23" id="id-411-2023-05-23"></a>

#### Fixed[​](https://docs.mapsindoors.com/changelogs/ios#fixed-5) <a href="#fixed-5" id="fixed-5"></a>

* The MapsIndoorsMapbox Cocoapod now uses the correct version of Mapbox

### \[4.1.0] 2023-05-17[​](https://docs.mapsindoors.com/changelogs/ios#410-2023-05-17) <a href="#id-410-2023-05-17" id="id-410-2023-05-17"></a>

#### Added[​](https://docs.mapsindoors.com/changelogs/ios#added-4) <a href="#added-4" id="added-4"></a>

* Mapbox version now 10.13.1 which adds:
  * Extrusions of Walls and Rooms

#### Fixed[​](https://docs.mapsindoors.com/changelogs/ios#fixed-6) <a href="#fixed-6" id="fixed-6"></a>

* Multi-line label cut-off
* Marker missing when selecting location
* Clustering icon size fix
* Mapbox 10.13.1 fixes some Layers glitching
* Fixed some known bugs

### \[4.0.3] 2023-04-21[​](https://docs.mapsindoors.com/changelogs/ios#403-2023-04-21) <a href="#id-403-2023-04-21" id="id-403-2023-04-21"></a>

#### Added[​](https://docs.mapsindoors.com/changelogs/ios#added-5) <a href="#added-5" id="added-5"></a>

* [MPMapControl.showInfoWindowOnClickedLocation](https://app.mapsindoors.com/mapsindoors/reference/ios/v4-doc/documentation/mapsindoors/mpmapcontrol/showinfowindowonclickedlocation) to control if info windows should be shown when a Location is selected

#### Fixed[​](https://docs.mapsindoors.com/changelogs/ios#fixed-7) <a href="#fixed-7" id="fixed-7"></a>

* Icons are now respecting zoom levels in Display Rules
* Labels are now respecting zoom levels in Display Rules inherited from the Location Type
* MPMapControl.hideFloorSelector now actually hides the floor selector

### \[4.0.2] 2023-04-13[​](https://docs.mapsindoors.com/changelogs/ios#402-2023-04-13) <a href="#id-402-2023-04-13" id="id-402-2023-04-13"></a>

#### Fixed[​](https://docs.mapsindoors.com/changelogs/ios#fixed-8) <a href="#fixed-8" id="fixed-8"></a>

* A number of rendering issues have been corrected.
* An issue that could prevent a route from being correctly created.

### \[4.0.1] 2023-04-05[​](https://docs.mapsindoors.com/changelogs/ios#401-2023-04-05) <a href="#id-401-2023-04-05" id="id-401-2023-04-05"></a>

#### Fixed[​](https://docs.mapsindoors.com/changelogs/ios#fixed-9) <a href="#fixed-9" id="fixed-9"></a>

* Fixed crash with Mapbox when panning around the map.

### \[4.0.0] 2023-03-31[​](https://docs.mapsindoors.com/changelogs/ios#400-2023-03-31) <a href="#id-400-2023-03-31" id="id-400-2023-03-31"></a>

Version 4 of the MapsIndoors SDK has changed significantly compared to version 3. There is a [migration guide](https://docs.mapsindoors.com/getting-started/ios/v4/v4-migration-guide) that describes the changes.

#### Added[​](https://docs.mapsindoors.com/changelogs/ios#added-6) <a href="#added-6" id="added-6"></a>

* Support for new map providers
  * MapsIndoors can now be used with the Mapbox v10 SDK.
* `goTo(entity:)`
  * A new method for moving the camera to MapsIndoors locations, this new method goTo() can be used with any class that implements MPEntity, which includes but is not limited to MPLocation, MPFloor, and MPBuilding.
* Solution Config
  * The SDK now supports the Solution Config.
  * This also introduces the new Main Display Rule, which is bundled into the solution config, along with collision handling and clustering.
* New Cocoapods
  * The main Cocoapod to use is either `MapsIndoorsGoogleMaps` or `MapsIndoorsMapbox` depending on the map engine to use.
    * Both of these Cocoapods are dependent on the `MapsIndoors` and `MapsIndoorsCore` Cocoapods and will automatically include them.
    * Most classes in `MapsIndoorsCore` are public but meant for communication between the core SDK and map platform specific code. These classes are not described in the reference docs. Refrain from using these classes unless you know what you are doing.

#### Changed[​](https://docs.mapsindoors.com/changelogs/ios#changed) <a href="#changed" id="changed"></a>

* Initialisation of MapsIndoors
  * The interface to initiate the SDK is improved for smaller and safer implementations.
  * Initialise MapsIndoors with `MPMapsIndoors.shared.load(apiKey: "YOUR_MAPSINDOORS_API_KEY")`
* Initialization of MapControl
  * In order to support multiple map engines an `MPMapConfig` is needed.
  * The `MPMapConfig` is then used to create a MapControl: `let mapControl = MPMapsIndoors.createMapControl(mapConfig: mapConfig)`.
* Display Rules
  * Display Rules have been reworked completely.
  * Display Rules are now reference based, thus any changes to a rule are instantaneous.
  * Display Rules can be reset with `reset()`. This will return the display rule to the state it has in the CMS.
* The iOS SDK Reference Docs have been modernised and are now available at [https://app.mapsindoors.com/mapsindoors/reference/ios/v4-doc/documentation/mapsindoors/](https://app.mapsindoors.com/mapsindoors/reference/ios/v4-doc/documentation/mapsindoors/)
* Many interface changes. See migration guide for help in migrating from MapsIndoors SDK v3.
* Minimum iOS version supported is iOS 13.
* Required Xcode version is Xcode 14.

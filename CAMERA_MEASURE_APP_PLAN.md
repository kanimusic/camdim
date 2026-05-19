# Interior Camera Dimension App - MVP Plan

## Goal

Android phone camera app for interior field work. The user can either take a new photo with the camera or import an already captured photo from the phone gallery. After the user enters a known reference dimension such as a pillar width, wall height, cabinet width, or structural opening, the app overlays estimated dimensions for nearby walls, fixtures, and structural elements.

This should be treated as a field estimation and annotation tool first, not a legal-grade measuring instrument.

## Recommended MVP

1. Camera/AR measuring screen
   - Live camera preview.
   - User taps two points on a known reference object.
   - User enters the real dimension in mm/cm/m.
   - App shows the reference line and scale.

2. Photo import screen
   - User imports an existing image from the phone gallery, file picker, or shared image.
   - App corrects image orientation using EXIF metadata.
   - User can crop or rotate the image before measuring.
   - Imported photos use the same reference-line and overlay workflow as newly captured photos.

3. Manual dimension overlay
   - User taps two points for another wall, fixture, column, or opening.
   - App calculates the estimated length using the reference scale or AR world coordinates.
   - User can edit label text, unit, and line position.

4. Plane-aware measurement
   - User selects whether the measurement is on the same wall/plane, floor plane, or a different object.
   - Same-plane measurements can use perspective correction.
   - Different-depth objects should use ARCore depth/plane data or be marked as lower confidence.

5. Capture and export
   - Save original photo plus dimension overlays.
   - Export annotated image.
   - Later: export PDF report per room/project.

## Technical Direction

Use native Android with Kotlin.

Core stack:
- Jetpack Compose: app UI.
- CameraX: camera preview, capture, and frame analysis.
- Android Photo Picker / Storage Access Framework: import existing photos.
- ARCore: plane detection, anchors, and depth data where supported.
- OpenCV: edge detection, line detection, perspective correction, camera calibration support.
- Room database: projects, rooms, captures, references, overlays.

Optional later:
- ML Kit or a custom model for detecting furniture, openings, cabinets, columns, and wall boundaries.
- Cloud sync for teams.
- PDF/CAD-style report generation.

## Measurement Strategy

### Mode A: 2D reference measurement

Best for a flat surface such as the same wall face. This mode works for both newly captured photos and imported existing photos.

Workflow:
1. User captures a photo.
2. User taps the two endpoints of a known dimension.
3. User enters real length.
4. App calculates pixel-to-real scale for that local plane.
5. User taps another line on the same plane.
6. App overlays estimated dimension.

Limitations:
- Works only when the measured lines are on the same plane or have similar depth.
- Perspective and lens distortion can cause visible error.
- Wide-angle camera distortion must be corrected or avoided.
- Imported photos may have unknown lens, zoom, cropping, or compression history, so the app should rely more heavily on the user's reference dimension.

### Mode B: ARCore world measurement

Best for live scanning and different-depth objects.

Workflow:
1. User slowly scans the room.
2. ARCore tracks camera pose and detects planes/depth.
3. User taps physical points in the camera view.
4. App creates AR anchors and computes real-world distance.
5. App overlays dimension labels on the live view and saved image.

Limitations:
- Requires ARCore-supported devices.
- Depth support varies by device.
- Plain white walls and shiny surfaces can reduce confidence.

### Mode C: Imported photo annotation

Best when the site photo was already taken before opening the app.

Workflow:
1. User selects an image from the gallery or file picker.
2. App loads the image into the project as a capture.
3. User optionally rotates/crops the image.
4. User taps a known reference dimension and enters the real length.
5. User adds measurement lines and labels.
6. App saves a non-destructive overlay on top of the original image.

Limitations:
- No live AR tracking is available from a single old photo.
- Accurate measurements require a visible known reference.
- Measurements on different depth planes should be marked as low confidence unless the user provides separate reference dimensions for each plane.

## Accuracy Policy

Show confidence rather than pretending every number is exact.

Suggested labels:
- High: AR plane/depth data is stable and both points are on the same detected plane.
- Medium: same photo plane with a nearby reference dimension.
- Low: different-depth objects, weak texture, oblique angle, or weak reference conditions.
- Very low: different depth with no reliable plane/depth support, severe blur, very short reference, or very low image quality.

Color policy:
- Reference line: green.
- Normal measurement line: blue.
- Low confidence measurement: orange.
- Very low confidence measurement: red.

Use wording such as "estimated" or "field estimate" in exported reports.

## Reliability Analysis

The app should actively analyze the image and the user's measurement conditions before presenting a dimension as reliable.

Image quality checks:
- Brightness/exposure: warn when the photo is too dark or blown out.
- Contrast: warn when wall edges and fixtures are hard to separate.
- Sharpness: warn when motion blur or focus blur makes point selection unreliable.
- Edge density: detect whether enough strong straight edges exist for snapping and validation.
- Resolution: warn when the imported photo is too small for short measurements.

Measurement condition checks:
- Reference length in pixels: longer visible references reduce error.
- Reference position: references near the image edge are more likely to be distorted.
- Same-plane assumption: same wall face is higher confidence than different-depth objects.
- Distance from reference: measurements closer to the reference are usually more reliable.
- Measurement line length: very short lines amplify point-tap errors.
- Angle consistency: lines parallel or perpendicular to a strong reference/structure are easier to verify.

Assistive analysis features:
- Snap tapped points to nearby strong edges/corners when available.
- Show confidence score per measurement, not just globally.
- Explain the reason for low confidence in plain language.
- Encourage a second reference dimension when the user measures another wall plane or depth layer.
- In AR mode, combine these image checks with ARCore plane/depth confidence.

## First Build Scope

Version 0.1 should include:
- Project list.
- Camera screen.
- Photo capture.
- Import existing photo from gallery/file picker.
- Reference line input.
- Manual measurement lines.
- Dimension overlay editor.
- Image quality analysis and per-measurement confidence labels.
- Save annotated image locally.

Leave automatic wall/furniture recognition for version 0.2+ after the measuring workflow feels reliable.

## Key Data Model

Project:
- id
- name
- createdAt

Capture:
- id
- projectId
- sourceType: camera, gallery, file, shared
- imageUri
- originalImageUri
- width
- height
- exifOrientation
- createdAt

ReferenceMeasure:
- id
- captureId
- pointA
- pointB
- realLengthMm
- planeType

MeasurementOverlay:
- id
- captureId
- pointA
- pointB
- estimatedLengthMm
- confidence
- label
- style

## Suggested Screens

1. Projects
   - List project folders by site/client.

2. Camera
   - Capture photo or enter AR measuring mode.

3. Import Photo
   - Select an existing site image from the gallery or file picker.
   - Rotate/crop before calibration if needed.

4. Calibrate
   - Tap reference endpoints and enter real dimension.

5. Annotate
   - Add measurement lines and labels.

6. Export
   - Save image/PDF with project, room, photo, dimensions, and notes.

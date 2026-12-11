# IoTIA dashboard design

Implemented for the operator's access-control task, using the supplied document's workflows. Visual styling is an implementation choice, not a user-approved brand.

## Layout

A dark green navigation rail anchors the desktop. The main area shows the latest detection beside the barrier, followed by searchable history. Allowlist and connection status are separate tabs. Below 800px the rail becomes a top navigation row and the work areas stack. Wide history tables scroll within their own container.

## Tokens and typography

Ink #17342f; muted text #526b65; primary green #005a43; navigation #0f4236; background #f3f7f5; borders #d7e3dd; white work areas. Semantic amber marks waiting/unknown and green marks confirmed connections/authorization. Use Segoe UI/Arial for familiar controls. Heading 29px, body 15px, compact data 12px, section headings 16px. Numeric results use tabular figures.

## Interaction

One signature motion: the barrier arm changes position only from a fresh device-reported state. A button click never fabricates an open state. Replay, simulation and inference are labeled separately. Unconfigured, offline, empty, loading and error states are visible; actuation controls stay disabled until the operator, worker and receiver are ready. Keyboard focus uses a blue outline; reduced-motion preferences disable transitions.

## Verification

Browser inspected navigation, allowlist and connections with unconfigured credentials, plus narrow-screen reflow. Screenshots are in .impeccable/review/. Live-data, authentication and physical-hardware behavior await service configuration. The mechanical design detector returned no findings. No generated or stock raster imagery ships in this interface.

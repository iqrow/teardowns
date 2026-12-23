---
term: Time synchronisation
aka: [timestamps, clock sync, sensor timing, PTP, PPS, hardware trigger, latency]
kind: process
plain: Time synchronisation gives every sensor reading a time stamp from one shared clock, taken when the quantity was measured.
does: It lets the estimator match each image, scan and motion reading to the moment it belongs to.
ask: Which clock stamped this reading, and was it stamped when it was measured or when it arrived?
cues:
  - Doubled edges in a point cloud while the robot turns
  - Time stamps that jump backwards or stay at zero
  - Error that grows with speed
range: At 1 m/s, a 100 ms difference between lidar and wheel data puts their positions 0.1 m apart.
trouble: The estimate keeps being corrected for errors that do not exist, and the robot sways. This happened on the sixth flight of the Mars helicopter Ingenuity, after one lost image put wrong time stamps on every later one.
at: [-0.3, 0.5, 0.135]
links:
  - {to: calibration, rel: see also}
  - {to: update-step, rel: see also}
  - {to: middleware, rel: see also}
  - {to: logging-and-replay, rel: see also}
variants:
  - label: Clock source
    items:
      - id: sync-trigger
        name: Trigger or pulse line
        plain: One electrical signal fires the sensors or marks the start of each second. Choose it when the sensors have a trigger, sync or PPS input and the robot moves fast. It is not available on a sensor without that input. A pulse marks the second without saying which one, so a message has to give the time as well.
        sources:
          - work: seeed-studio-multi-sensor-time-synchronization
            page: "3.3.2 Selecting a Synchronization Method"
            quote: "Hardware trigger/sync line Device supports Trigger, PPS, or Sync Highest accuracy; aligns the actual sampling instants"
            flag: maker's tutorial; the fast-motion rule is inferred
          - work: seeed-studio-multi-sensor-time-synchronization
            quote: "PPS provides the second boundary; the message provides absolute time"
            flag: maker's tutorial
      - id: sync-ptp
        name: Network time (PTP)
        plain: The devices share one precise clock over Ethernet. Choose it for Ethernet lidars, cameras and several computers. It needs time stamping in the network hardware.
        sources:
          - work: seeed-studio-multi-sensor-time-synchronization
            page: "3.3.2 Selecting a Synchronization Method"
            quote: "PTP (IEEE 1588) Devices and NICs support hardware timestamping Suitable for Ethernet LiDARs, cameras, and multi-computer systems"
            flag: maker's tutorial
      - id: sync-ntp
        name: Ordinary network time (NTP, chrony)
        plain: The computers' clocks are set over any network. Choose it for computers that lack PTP hardware. It is wrong as the only step, because each sensor's own clock still needs converting.
        sources:
          - work: seeed-studio-multi-sensor-time-synchronization
            page: "3.3.2 Selecting a Synchronization Method"
            quote: "Easy to deploy for host clock synchronization; accuracy depends on the network"
            flag: maker's tutorial
          - work: seeed-studio-multi-sensor-time-synchronization
            page: "3.3.3 Host Clock Synchronization"
            quote: "Matching host clocks alone is not sufficient; the driver must still convert the sensor's device time correctly."
            flag: maker's tutorial
      - id: sync-pairing
        name: Pairing messages in software
        plain: The program groups messages whose time stamps lie close together. Choose it when the stamps are already right and only the grouping is missing. It cannot repair a wrong stamp.
        sources:
          - work: seeed-studio-multi-sensor-time-synchronization
            page: "3.3.2 Selecting a Synchronization Method"
            quote: "Only pairs nearby messages; cannot repair incorrect timestamps"
            flag: maker's tutorial
sources:
  - work: seeed-studio-multi-sensor-time-synchronization
    quote: "Whenever possible, the driver should set header.stamp to the sampling time, rather than the callback start time or message publication time."
    flag: maker's tutorial
  - work: seeed-studio-multi-sensor-time-synchronization
    quote: "During rotation, even a few milliseconds of error can produce duplicated edges in a point cloud."
    flag: maker's tutorial
  - work: havard-grip-surviving-an-in-flight-anomaly
    page: Flight Six anomaly
    quote: "This glitch caused a single image to be lost, but more importantly, it resulted in all later navigation images being delivered with inaccurate timestamps."
  - work: havard-grip-surviving-an-in-flight-anomaly
    page: Flight Six anomaly
    quote: "leading to estimates being constantly “corrected” to account for phantom errors. Large oscillations ensued."
deeper: The next level would hold clock drift, trigger wiring, exposure midpoint, transport delay, delay estimation and motion correction inside one scan.
---

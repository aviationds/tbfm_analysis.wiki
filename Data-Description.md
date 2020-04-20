The output data from these steps are generally intended as a **starting point** for more advanced analysis.

The FAA has provided an operational context document that describes each feature in this dataset. 

Look at section 4.1.1 of the attached document for more details: http://connect.lstechllc.com/files/TBFM%20Operational%20Context%20Document%20v1.0_20180904_Final.docx 

For convenience, a short description of the fields are described here:
### AID
Aircraft’s current identification. The format is one uppercase alphabetic character followed by one to six alphanumeric characters.

### Dap
Aircraft’s Departure airport code or Fix name. The format is one alphanumeric character followed by two to eleven alphanumeric, “_”, or “/” characters.

### Apt
Aircraft’s destination airport code name. The format is three to nine alphanumeric characters.

### Fps
Aircraft’s Flight Plan Status. The format is either FP_TYPE_INVALID, PROPOSED, ESTIMATED, DEPARTED, BLOCKED_SLOT, ACTIVE, LANDED, or INVALID_FP_STATUS.

### Acs
Current Aircraft Status: The format is either PROPOSED, ACTIVE, TRACKED, LOST, DROPPED, INACTIVE, LANDED, or UNKNOWN_STATUS.

### Typ
Aircraft type, See NAS-IR-8217. The format is one to three uppercase or lowercase alphanumeric characters (optional) and one uppercase alphabetic character followed by one to three uppercase or lowercase alphanumeric characters (optional).

### Eng
Engine type. The format is either PISTON, TURBO_PROP, JET, or INVALID_ENGINE_TYPE.

### Bcn
Aircraft’s Beacon code. The format is four integer characters with values between 0-7.

### Spd
Speed that is filed within the Aircraft’s Flight plan indicating the speed the flight plans to fly (filed speed is in either knots or Mach number). The format is one to three integer characters between 0-9 followed by a “.” followed by one integer character between 0 and 9 OR one integer character between 0 and 9 followed by a “.” followed by two integer characters between 0 and 9.

### Ara
Aircraft’s assigned requested altitude (feet) or Visual Flight Rules or On Top. The format is either an integer between -100000 and 100000 or “VFR” or “OTP”.

### Ina
Aircraft’s Interim Altitude. The format is an integer character between 1 and 9 followed by two to five integer characters between 0 and 9.

### Trw
Aircraft’s TRACON assigned runway, not used by TMA.  The format is one to two integer characters between 0 and 9 followed by either “R”, “L”, or “C”.

### Drw
Departure Runway Name from Host/En Route Automation Modernization (ERAM). The format is one to nine uppercase alphanumeric characters including “_”.

### Tds
Current Track Data Source. The format is one uppercase alphabetic character followed by two uppercase alphanumeric characters.

### Cfx
Coordination Fix from most upstream ARTCC. The format is two to twelve alphanumeric characters including “/” and “_”.

### Ctm
Coordination Time from most upstream ARTCC. The format is “YYYY-MM-DDThh:mm:ss” where: YYYY indicates the year, MM indicates the month, DD indicates the day, T indicates the start of the required time section. This data element may also be left empty.

### Etd
Estimated Departure Time – This is an estimate of when the aircraft actually departed, after the fact. The format is “YYYY-MM-DDThh:mm:ss” where: YYYY indicates the year, MM indicates the month, DD indicates the day, T indicates the start of the required time section. This data element may also be left empty.

### Std
Scheduled Departure Time – This is set only if the aircraft was manually scheduled by the TMC. The format is “YYYY-MM-DDThh:mm:ss” where: YYYY indicates the year, MM indicates the month, DD indicates the day, T indicates the start of the required time section. This data element may also be left empty.

### Etm
Estimated Departure Clearance Time (EDCT), this is the time from Host/TFMS. The format is “YYYY-MM-DDThh:mm:ss” where: YYYY indicates the year, MM indicates the month, DD indicates the day, T indicates the start of the required time section. This data element may also be left empty.

### Est
Estimated Departure Clearance Status:  FAA (Using FAA coordination time or STD) or En Route Departure Capability (EDC) (Using Expect Departure Clearance Time (EDCT) time (if 4.1.1.20 Etm non-zero)). The format is either “FAA” or “EDC”.

### a10
Filed Flight Plan Field 10A Route. The format is six to nine-hundred and forty alphanumeric characters including ".", "/", "_", "+", and "*".

### b10
Filed Flight Plan Field 10B Route. The format is six to nine-hundred and forty alphanumeric characters including “.”, “/”, “_”, “+”, and “*”.

### c10
Filed Flight Plan Field 10C Route. The format is six to nine-hundred and forty alphanumeric characters including “.”, “/”, “_”, “+”, and “*”.

### tcr
TMA Converted Route. The format is a string of uppercase or lowercase alphanumeric characters including “0000”, “/”, “.”, “_”, “+”, “*space*” and there is no limit on string length.  For example, “KATL/0000 JCKTS/0000 JAMMR/0000 MEI/0000/KAEX/0000”.

### tra
TRACON Name – This is a system adapted TMA TRACON name or “EDC” name. The format is one uppercase alphabetic character followed by two uppercase alphanumeric characters.

### mfx
Meter Fix Name – Meter Fix is a generic term referring to a waypoint, which is at a distance from the destination airport, at which full scheduling (constraint application and deconfliction) is performed within TBFM software.  The format is one to forty-eight uppercase or lowercase alphanumeric characters including “_”, “/”, “.”, and “-”.

### gat
Gate Name – A gate is a region in which arrival aircraft enter the TRACON.  A feeder gate may contain one or more MREs.  The typical TRACON has four feeder gates, one each to the North East, North West, South East and South West of the airport. The format is one to forty-eight uppercase or lowercase alphanumeric characters including “_”, “/”, “.”, and “-”.

### dfx
Display Fix Name – An optional arc where ETA and STA may be displayed. ETA and STA at the Display Point are based on a calculated schedule referenced to the Meter Point. (may be NULL). The format is one to forty-eight uppercase or lowercase alphanumeric characters including “_”, “/”, “.”, and “-”.

### sfx
Scheduling Fix Name – It is a waypoint, which is at a distance from the destination airport, at which full scheduling (constraint application and deconfliction) is performed within TBFM software.  Scheduling in TBFM is performed by the Dynamic Planner (DP).  DP provides schedule deconfliction at two locations, at the runway or final approach fix and the scheduling fix. (may be NULL). The format is one to forty-eight uppercase or lowercase alphanumeric characters including “_”, “/”, “.”, and “-”.

### oma
Outer Meter Arc (OMA) Name – It is an arc defined in adaptation with both range and angular extent, referenced to a Center-Terminal Radar Approach Control Automatic System (CTAS) meter fix.  When adapted, the outer meter arc is used to provide an ETA and STA referenced to the intersection of the aircraft route with the outer meter arc. (may be NULL). The format is one to forty-eight uppercase or lowercase alphanumeric characters including “_”, “/”, “.”, and “-”.

### ooa
Outer Outer Arc Name – It is an arc defined in adaptation that is specified by an arc center point, a range and an angular extent.  An Outer-outer arc is associated with one or more Outer meter arcs.  When adapted, the Outer-outer arc is used to provide an ETA and STA referenced to the intersection of the aircraft route with the Outer-outer arc. (may be NULL). The format is one to forty-eight uppercase or lowercase alphanumeric characters including “_”, “/”, “.”, and “-”.

### o3a
Outer Third Arc Name – It is an arc defined in adaptation with both range and angular extent, referenced to an Outer-Outer Arc.  When adapted, the Outer-Three Arc is used to provide an ETA and STA referenced to the intersection of the aircraft route with the Outer-Three Arc. (may be NULL). The format is one to forty-eight uppercase or lowercase alphanumeric characters including “_”, “/”, “.”, and “-”.

### o4a
Outer Fourth Arc Name – It is an arc defined in adaptation with both range and angular extent, referenced to an Outer-Three Arc.  When adapted, the Outer-Four Arc is used to provide an ETA and STA referenced to the intersection of the aircraft route with the Outer-Four Arc.  (may be NULL). The format is one to forty-eight uppercase or lowercase alphanumeric characters including “_”, “/”, “.”, and “-”.

### rwy
Arrival Runway Name – Runway assignment for arrival aircraft only. The format is one to nine uppercase alphanumeric characters including “_”.

### cfg
Configuration Name – This is an internal system-adapted configuration name. The format is one to forty-eight uppercase or lowercase alphanumeric characters including “_”, “/”, “.”, and “-”.

### cat
Flight Plan Category. The format is either AC_FP_CATEGORY_INVALID, DEPARTURE, ARRIVAL, OVERFLIGHT, SATELLITE_ARRIVAL, SATELLITE, DEPARTURE_ARRIVAL, SATELLITE_DEPARTURE, SATELLITE_TO_EXTERNAL, EXTERNAL_TO_SATELLITE, OPEN_SLOT, LANDED_ZN, LOST_TRK, COAST_TRK, ARTCC_TRK, DADS_TRK, ETMS_TRK, PAS_TRK, UNKNOWN_TRK, AMBIGUOUS_CATEGORY, or INVALID_AC_FP_CATEGORY.

### scn
Stream Class Name – Stream class is the set of aircraft of specific type(s) that will cross a particular feeder gate meter fix (e.g., all jets crossing LANDR).  Attributes considered when assigning flights to a stream class; aircraft engine class, assigned CTAS meter fix, airport configuration anticipated for the time of landing at the arrival airport, departure fix, and filed altitude. The format is one to forty-eight uppercase or lowercase alphanumeric characters including “_”, “/”, “.”, and “-”.

### Mfx
Meter Fix Name - Meter Fix is a generic term referring to a waypoint, which is at a distance from the destination airport, at which full scheduling (constraint application and deconfliction) is performed within TBFM software. The format is one to forty-eight uppercase or lowercase alphanumeric characters including “_”, “/”, “.”, and “-”.

### Eta_o4a
Estimated time of arrival (ETA) at outer fourth arc. ETA is the time at which the aircraft is estimated to cross the MRE [e.g. runway threshold, MRE, Final Approach Fix (FAF)].  The ETA is determined without any restrictions imposed by other aircraft or airspace constraints. A non-radar-based ETA is derived from an aircraft’s flight plan.  It is used until the aircraft is tracked by radar. A radar-based ETA is computed based on the aircraft’s current position and velocity estimates given by the surveillance processor, the expected route, speed, altitude profile of the aircraft to the threshold, and the projected wind.   The ETA is the earliest time an aircraft would cross a fix or runway threshold if allowed to follow its assigned flight path without being impeded by separation constraints to other aircraft and with no weather or air traffic control restrictions are placed on the aircraft flight. The format is “YYYY-MM-DDThh:mm:ss” where: YYYY indicates the year, MM indicates the month, DD indicates the day, T indicates the start of the required time section. This data element may also be left empty.

### Eta_o3a
Estimated time of arrival at outer third arc (See ETA at outer fourth arc). The format is “YYYY-MM-DDThh:mm:ss” where: YYYY indicates the year, MM indicates the month, DD indicates the day, T indicates the start of the required time section. This data element may also be left empty.

### Eta_ooa
Estimated time of arrival at outer outer arc (See ETA at outer fourth arc). The format is “YYYY-MM-DDThh:mm:ss” where: YYYY indicates the year, MM indicates the month, DD indicates the day, T indicates the start of the required time section. This data element may also be left empty.

### Eta_oma
Estimated time of arrival at outer meter arc (See ETA at outer fourth arc). The format is “YYYY-MM-DDThh:mm:ss” where: YYYY indicates the year, MM indicates the month, DD indicates the day, T indicates the start of the required time section. This data element may also be left empty.

### Eta_mfx
Estimated time of arrival at meter fix (See ETA at outer fourth arc). The format is “YYYY-MM-DDThh:mm:ss” where: YYYY indicates the year, MM indicates the month, DD indicates the day, T indicates the start of the required time section. This data element may also be left empty.

### Eta_dfx
Estimated time of arrival at display point (See ETA at outer fourth arc). The format is “YYYY-MM-DDThh:mm:ss” where: YYYY indicates the year, MM indicates the month, DD indicates the day, T indicates the start of the required time section. This data element may also be left empty.

### Eta_sfx
Estimated time of arrival at scheduling fix (See ETA at outer fourth arc). The format is “YYYY-MM-DDThh:mm:ss” where: YYYY indicates the year, MM indicates the month, DD indicates the day, T indicates the start of the required time section. This data element may also be left empty.

### Eta_rwy
Estimated time of arrival at runway (See ETA at outer fourth arc). The format is “YYYY-MM-DDThh:mm:ss” where: YYYY indicates the year, MM indicates the month, DD indicates the day, T indicates the start of the required time section. This data element may also be left empty.

### Mfx
Meter Fix Name – Meter Fix is a generic term referring to a waypoint, which is at a distance from the destination airport, at which full scheduling (constraint application and deconfliction) is performed within TBFM software. The format is one to forty-eight uppercase or lowercase alphanumeric characters including “_”, “/”, “.”, and “-”.

### Sta_o4a
Scheduled time of arrival (STA) at outer fourth arc.  An STA is the desired time that an aircraft should cross an MRE.  It takes other flights, constraints and airspace configuration into account.  An STA is the result of the TMA scheduler calculating an arrival time according to parameters such as spacing, aircraft performance, and weather. The format is “YYYY-MM-DDThh:mm:ss” where: YYYY indicates the year, MM indicates the month, DD indicates the day, T indicates the start of the required time section. This data element may also be left empty.

### Sta_o3a
STA at outer third arc (See STA at outer fourth arc). The format is “YYYY-MM-DDThh:mm:ss” where: YYYY indicates the year, MM indicates the month, DD indicates the day, T indicates the start of the required time section. This data element may also be left empty.

### Sta_ooa
STA at outer outer arc (See STA at outer fourth arc). The format is “YYYY-MM-DDThh:mm:ss” where: YYYY indicates the year, MM indicates the month, DD indicates the day, T indicates the start of the required time section. This data element may also be left empty.

### Sta_oma
STA at outer meter arc (See STA at outer fourth arc). The format is “YYYY-MM-DDThh:mm:ss” where: YYYY indicates the year, MM indicates the month, DD indicates the day, T indicates the start of the required time section. This data element may also be left empty.

### Sta_dfx
STA at display point (See STA at outer fourth arc). The format is “YYYY-MM-DDThh:mm:ss” where: YYYY indicates the year, MM indicates the month, DD indicates the day, T indicates the start of the required time section. This data element may also be left empty.

### Sta_sfa
STA at scheduling fix (See STA at outer fourth arc). The format is “YYYY-MM-DDThh:mm:ss” where: YYYY indicates the year, MM indicates the month, DD indicates the day, T indicates the start of the required time section. This data element may also be left empty.

### Sta_rwy
STA at runway (See STA at outer fourth arc). The format is “YYYY-MM-DDThh:mm:ss” where: YYYY indicates the year, MM indicates the month, DD indicates the day, T indicates the start of the required time section. This data element may also be left empty.

### Mfx
Meter Fix Name - Meter Fix is a generic term referring to a waypoint, which is at a distance from the destination airport, at which full scheduling (constraint application and deconfliction) is performed within TBFM software. The format is one to forty-eight uppercase or lowercase alphanumeric characters including “_”, “/”, “.”, and “-”.

### Sfz
Scheduling Frozen flag. STA freezes either when a flight traverses a specific MRE known as a “freeze horizon” or if manually frozen by a TMC.  Once an STA is frozen for a flight, it is no longer subject to further change. The format is either NO or YES.

### Sus
Scheduling suspended flag. Suspending a flight removes the aircraft from being scheduled by TBFM. The format is either NO or YES. Some examples of the use of suspend are:
To remove a medical evacuation (MEDEVAC) or emergency aircraft that will not be a part of the normal flow, if coordinated with TRACON
To remove an open slot from the timeline
An unanticipated aircraft enters the airspace and it is suspended to prevent it having to be de-conflicted

### Man
Manually Scheduled Flag. Indicates a flight has been manually scheduled by a TMC). The format is either NO or YES.

### Rfz
Runway Frozen Flag. Indicates when Aircraft’s runway assignment has been frozen and is not subject to further change). The format is either NO or YES.


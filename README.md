    README: LARGE-PARTICLE TRAJECTORY DATA
    ====================================

    1. DATASET OVERVIEW
    -------------------
    This dataset contains the trajectories of the intruders obtained from experiments
    on bidisperse granular mixtures subjected to periodic shear. The data are provided
    as MATLAB MAT files, organized by experimental repeat and experimental condition.

    2. DIRECTORY STRUCTURE
    ----------------------
    Trajectory Data/
        Repeat-1/
            <experimental condition>/
                positionLarge.mat
        Repeat-2/
        Repeat-3/
        Repeat-4/
        Repeat-5/

    Repeat-x denotes the x-th experimental repeat. Experiments with the same
    condition may appear in multiple repeat directories. Not all conditions
    have five repeats. Each of Sets 1-12 has at least three experimental repeats.

    Directory     Number of MAT files
    Repeat-1      108
    Repeat-2      106
    Repeat-3      100
    Repeat-4        5
    Repeat-5        4
    Total         323

    3. FOLDER NAMING CONVENTION
    ---------------------------
    Example: 120mm-0.13Hz-tri-R6-L200-d10-h8-PE

    Field     Description
    120mm     Shear displacement amplitude, A = 120 mm.
    0.13Hz    Shear frequency, f = 0.13 Hz.
    tri       Triangular displacement waveform, corresponding to constant
              shear speed within each half-cycle, with direction reversal
              between successive half-cycles.
    R6        Large-to-small particle diameter ratio, R = 6.
    L200      Horizontal distance, L = 200 mm.
    d10       Small-particle diameter, d = 10 mm.
              If the d field is omitted, d = 5 mm.
    h8        Initial vertical (y-direction) position of the large particle,
              8 cm above the bottom of the experimental cell (h = 8 cm).
              If the h field is omitted, h = 4 cm.
    PE        Particle material designation: polyethylene (PE).
              The suffix W identifies another material-specific condition.
              If no material suffix is specified, the material is
              polyoxymethylene (POM).

    The d and h fields and the material suffix are optional. When omitted,
    their respective default values are d = 5 mm, h = 4 cm, and POM.
    The suffix old is retained from the original experiment folder names;
    its status should be confirmed before combining these data with other runs.
    The spelling trI in one folder is a capitalization variant of tri.

    4. DATA FILES AND VARIABLES
    ---------------------------
    Each positionLarge.mat file contains the following five variables, where
    n is the number of recorded image frames in the corresponding experiment.

    Variable		Dimensions	Description
     tPhoto			1 x n or n x 1	Image frame indices.
     tReal			1 x n or n x 1	Actual times corresponding to the frames.
     centerLargeTotal		n x 2		Position coordinates (x, y) of the large
				    	    particle at each recorded time.
     errorVec		n x 1            	Image recognition error flags. A value
				   	 of 0 indicates no recognition error.
     centerPTotal		n x 2		Position coordinates (x, y) of the marker
					    on the large particle at each recorded
					    time. The marker is used to distinguish
					    the large particle from small particles.

    5. NOTES ON DATA USE
    --------------------
    The i-th elements of tPhoto, tReal and errorVec correspond to the i-th
    rows of centerLargeTotal and centerPTotal. The first and second columns
    of both coordinate matrices represent the x and y coordinates, respectively.
    The number of recorded frames may vary between experiments.

    Consult errorVec before trajectory analysis. Frames with nonzero error
    flags should be inspected before use. The time and coordinate units are
    not specified here and should be confirmed before quantitative analysis.

    In MATLAB, the data can be loaded using:
        data = load('positionLarge.mat');
        t = data.tReal(:);
        xy = data.centerLargeTotal;
        valid = data.errorVec(:) == 0;

    The colon indexing converts either orientation of the time vector into
    a column vector. The valid vector identifies frames with no reported
    image recognition error.

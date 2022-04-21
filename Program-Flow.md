In this section we will walk through the process of initializing the BCR script and performing an angle-dependent measurement of the Stokes parameters of a specimen. These steps are also described in the Jupyter Notebook master.ipynb in the root directory of the project.
First we import the BCR module and create an instance for our experiment.

    > from BCR import BCR
    > user = ’Naor Scheinowitz’ exp = BCR(user)

    Welcome to the Beetle Classifier Robot. Great to have you back!
    Resource manager used: Resource Manager of Visa Library at C:\Windows\system32\visa32.dll

    Detected devices: (’ASRL1::INSTR’, ’GPIB0::1::INSTR’, ’GPIB0::2::INSTR ’)
    Initializing new connections with ESP with identifiers: [’GPIB0::1’, ’ GPIB0::2’].
    Initializing connection with camera

With everything loaded, the user can interface directly with the different devices. The fol- lowing commands rotate the specimen by 10 degrees, move the imaging stage to position 20 degrees, and take 5 images, respectively.

    exp.sample.move(10,’relative’) exp.big_arm.move(20,’absolute’) exp.cam.take_images(5)

It is highly recommended to check the camera exposure settings before actually starting a measurement sequence. This can be done automatically:

    exp.cam.auto_expose(E_start=0.01, target=220, margin=20)

The script will start taking images at exposure E Start (in seconds) and adjust the exposure time until the brightest pixel has reached a value of target±margin. The exposure can also be set manually:

    exp.cam.set_settings({’exposure’: 0.1})

Once a satisfactory exposure is achieved, one can start a measurement sequence with one of
the built-in functions of the BCR class.

    readme = ’Test measurement’ exp.beetle_polarization(
    mode=’create’,
    angle_in=30, # phi_in
    angles_out=[0, 90], # bounds of phi_out step_size=10, # step size of phi_out 
    readme=readme ,
    name=’Test measurement’, 
    repeats =10
    )

An important note is that any amount of metadata that is passed with the metadata keyword argument is saved to the HDF5 data file of this experiment. It is advised to write important information either there or in the `readme` field.
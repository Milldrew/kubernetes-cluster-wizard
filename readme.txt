Uses: blessed and node-pty to along with nestjs for TUI flow
this repository is for creating a kubernetes cluster wizard

For setting up kubernetes cluster remotely.

User story

Run program via commandline

command: kubernetes-cluster-wizard

checks for ~/.kubernetes-cluster-wizard.json
Uses the wizrd for setting up the config file

{ 
  "controlPlaneNodes": [{
    ipAdress: string,
    isSetup: boolean
  }],
  "workerNodes": [{
    ipAdress: string,
    isSetup: boolean
  }]
}

if controlPlane is not setup then start into  controlPlane setup

If the controlPlane is setup check if the workerNodes 



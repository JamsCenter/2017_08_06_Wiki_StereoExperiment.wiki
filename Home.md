Mobile phones are challenging in therms of optimisation.       
It is a big challenge for a cardboard to render: 1.000.000+ triangles, shadows, lights, reflections...      
It is even worst when you want to double it by giving stereo view !       
![](https://i.ytimg.com/vi/wZj_1gWn1Fg/maxresdefault.jpg)   
But is it impossible ?       
      
Maybe if we use lots of photo in stereo view of our environment and switch for one to an other, we could have the quality of Cinema 4D for cardboard applications with a stereoscopic view :)       
       
That the objective of this experiment.       
Explore the possibilities and the limits of this idea.     

# Draft memo
## Perfect Stereo Photo
![](http://www.richkurz.com/life/balloon/StereoPair.jpg)      
http://www.richkurz.com/life/balloon/StereoPair.jpg      

## Questions to explore
- Can we make stereo photo of google map environment ?
- Is the technique is already existing ? ;)


# Draft Observation
## Depth experiment
### My question
 If I need to make a stereo app in Unity, what is the distance between the two cameras I have to set in aim to have a feeling of depth ?        
![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTHme_NrfG0j5pGmNu5nXbuFnx8aAFKojugLdOixFE3IEci-ajPHA)     

### The observation n°1
 In Unity 0.06 unity of distance should be enough between the camera to create depth in the user look.    
But apparently have a camera distance of:     
- 0.06: Create almost not depth    
- 1: Give the feeling of depth without having the user to focus     
- 5: Give the a great feeling of depth but the brain have to focus first    
- 10: the brain do not understand, but when it succeed to focus... you have a nice feeling of depth on far distance.     
        
If you want to try, experiment that. Try this [APK](https://github.com/JamsCenter/2017_08_06_Wiki_StereoExperiment/raw/master/Application/Experiments/2017_08_07_00H_StereoDepthExperiment.apk)       

### The observation n°2
If the user start with a camera distance of 0.06<->3 , he does not need to focus      
If the user start with a camera distance of 0.4+, he need to focus for the brain to translate the depth      
If the user start with a camera distance of 10+, the brain has some real difficulty to translate the depth     
But if you start at 0.06 and increase the distance smoothly, the user will almost not feel the difference !    

![](https://github.com/JamsCenter/2017_08_06_Wiki_StereoExperiment/blob/master/WebRef/ExperimentDepth02.gif?raw=true)  


## Create Depth without Stereo
### Question
How can we create detph without stereo rendering ?

### Observation n°1: Shadow
Having shadow allow the brain to understand the depth in the image
### Observation n°2: Rotation 
Having a camera movement give all the brain need to understand a 3D environement
### Observation n°2: Overlapping
Having object one in front a other one give indicator to the brain of which is the nearest.
## Nice Links
- What is stereo depth: https://www.codeproject.com/Articles/257340/Creating-D-Image-from-DepthMap       
![](https://www.codeproject.com/KB/graphics/3dgenerator/DoubleTes.jpg)

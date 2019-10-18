## TASK DESCRIPTION
Interpolacja liniowa punktów na podstawie danych odometrii:
inicjalizacja ruchu w punkcie (0,0,0) [x,y,theta], kolejne sterowania wyznaczane na podstawie odometrii (obracam robota, aż jego orientacja wynikająca z odometrii będzie zgodna z wymaganą. Analogicznie z ruchem liniowym - jadę prosto, aż osiągnę minimalną odległość do kolejnego punktu ścieżki)

Linear interpolation of points using odometry data.
A movement is inicialized in point (0,0,0) [x,y,theta] and next control points are counted realing on robot's odomentry sensor (turning robot till the given angle and moving forward till going to minimum distance from the given point).

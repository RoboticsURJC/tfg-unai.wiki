# Introducción

En esta wiki se irán añadiendo ideas, planteamientos de problemas y actualizaciones según se vaya construyendo el proyecto.
Iremos dividiendo esta sección en distintas páginas dependiendo del tema que se esté manejando en cada momento.

## Planteamiento de ideas e investigación del estado del arte.

Tras un par de semanas investigando sobre proyectos existentes de temáticas parecidas, que podremos ver en la futura bibliografía de la memoria del TFG, hemos sacado en claro varias ideas que se pueden llevar a cabo, unas más originales que otras:

 - Realización de un robot que sigue una baliza móvil emisora de una señal de radio. Esta baliza puede ser portada por una persona, haciendo que el robot pueda ayudarle en tareas de transporte de materiales, ya bien sean maletas, la compra o ladrillos en una obra. En este proyecto serían importantes campos como la navegación global y local, el control, y el desarrollo de un diseño de sensor rotatorio de radio de 360º, pudiendo identificar desde qué dirección viene la señal.
 - Programación de un robot ya existente de 4 ruedas y con un brazo para realizar tareas de recolección de objetos así como de ordenación de espacios. Por ejemplo para recoger las hojas del patio, los juguetes de los niños o incluso hacer la compra. Para este proyecto serían importantes áreas como la navegación global y local, el control, la visión artificial y algunos campos de la IA.
 - Robot bípedo con ruedas en los extremos de lo que serían las piernas. Este es un diseño muy dinámico en cuanto al movimiento se refiere, por lo que el proyecto podría basarse en esto con ideas adicionales como la capacidad de subir escaleras con la fisionomía anteriormente descrita. En este proyecto serían importantes campos como la navegación global y local, el control, la robótica bípeda e incluso algunas áreas de la IA como el aprendizaje por refuerzo.

### Idea final

Finalmente se ha concretado una idea parecida a la primera: un robot de ayuda al transporte de mercancías. Se trata de un robot de cuatro ruedas de bajo coste equipado con una cesta o caja, y con las siguientes capacidades: autolocalización y navegación en el entorno, seguimiento de una persona (queda por determinar si mediante una baliza visual o física, de radio o wifi) o seguimiento de trayectorias, ya bien sea de un punto A a un punto B o una trayectoria cerrada, realizando paradas para carga o descarga. La función de seguir a una persona puede ayudar a una persona mayor a hacer la compra más cómodamente, o a un obrero a transportar materiales o herramientas, mientras que la función de trayectoria puede hacer las veces de cinta transportadora, siendo este robot mucho más versátil en cuanto al transporte y movilidad se refiere, ya que se puede cambiar la trayectoria en cualquier momento para adaptarse a distintas necesidades, como podría ser, por ejemplo, en un almacén a la hora de colocar las mercancías o a la hora de cargar los camiones. La función de trayectoria cerrada en cambio, podría usarse en naves o talleres grandes para trasladar herramientas o materiales de forma periódica entre puestos de trabajo contiguos, sin necesidad de trasladar al operador en cuestión, optimizando así su tiempo de trabajo y disminuyendo la fatiga.

Una vez concretada la idea podemos comenzar con la investigación de los campos más importantes como las técnicas de localización, navegación, y ejemplos parecidos, como pueden ser los robots guías existentes en algunos museos. Podemos enumerar algunos de los conocimientos adquiridos en esta parte del proceso:

 - Una aproximación de [navegación global basada en trayectorias por las tangentes de los objetos](https://journals.sagepub.com/doi/epdf/10.5772/56613).
 - Ciertas correciones sobre el algoritmo de VFF para navegación local, añadiendo [ventanas de seguridad](https://gsyc.urjc.es/jmvega/research/pubs/2008-finalProject-guideRobot.pdf) para evitar mínimos locales y poder pasar por huecos estrechos.
 - [Controladores de redes neuronales para navegación local](https://reader.elsevier.com/reader/sd/pii/S1877050915037801?token=D124B2B21993B25ADAE5D0FFDCCC559AC6A70B27139A15F1D405A7CC4630207EA17AE16BDF476A7811DB8DBC53D50BE5&originRegion=eu-west-1&originCreation=20221017205027) en espacios dinámicos urbanos (en exteriores).
 - [No se suelen usar RFID para localización](https://d1wqtxts1xzle7.cloudfront.net/71282624/08573764-with-cover-page-v2.pdf?Expires=1665945969&Signature=WnG~RhVafZZNwTVCq2AJ0txBo3-8FwnrTjcYmmKKLqWX~8tCSHAxWeXT1Q995J2SXabPJsuw7tZFnBxi3754W8aai05oeyAh-qca-3sEBS3maHkAsrcVaerjoInUbx9SIjWsMjf-RY2~2ATWFK-jMCWpviQA31399KGs5LqEpibZAqNVUo9rqfNfr8xsJiuXfJ31bXYcrVrk4iJWfjqNbIv7yvtrvANT6GI2Xw3-x4Uir5R78ka010Iu1C0iyrsANKUgqfyTyCsyNoMqjLlPkVx708kWOpXZCO6yCjQxqdzWfiYOT18XATOQZa4V42HvKHNDZhodPtv35DxikvHZhw__&Key-Pair-Id=APKAJLOHF5GGSLRBV4ZA) por su alta incertidumbre.
 - [Localización de Markov](https://www.jair.org/index.php/jair/article/view/10246/24395) con y sin asumir la suposición de Markov.
 - [Localización con el método EKF (Extended Kalman Filter) vs DR (Dead Reckoning o Navegación por estima)](https://koreascience.kr/article/JAKO201225067512393.pdf)


**1. Project overview**

A browser-based utility designed to simplify LoadRunner VuGen API script creation by generating C source files from user-configured API requests.

**2. Live application**

Open Request Forge

**3. Key features**
- Web HTTP/HTML script generation.
- Web Services script generation.
- HTTP methods and endpoint configuration.
- Custom headers and request bodies.
- Live C code preview.
- ZIP export of generated files.
  
**4. Application screenshot**
 <img width="1206" height="623" alt="image" src="https://github.com/user-attachments/assets/4c58d305-7608-45da-a488-a393c523106f" />


**5. How to use**

1. Open the application.
2. Select the output protocol.
3. Configure the API endpoint.
4. Select the HTTP method.
5. Enter headers and request body if required.
6. Review the generated code.
7. Download the ZIP package.
   
**6. Generated output**
File	Purpose
vuser_init.c	Initialization
Action.c	Main API actions
vuser_end.c	End-of-test cleanup
README.txt	Usage notes

**7. Limitations**
- Generated scripts require validation in the target VuGen installation.
- Correlation and parameterization may require manual implementation.
- Runtime settings must be configured separately.

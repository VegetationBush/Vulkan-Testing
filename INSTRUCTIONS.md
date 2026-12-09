(thanks chatgpt)

# Vulkan setup checklist: from zero to drawing pixels

Vulkan is a low-level graphics API, so before you can draw a triangle, you need to set up several objects and explicitly verify that your GPU supports the features you need.

The easiest way to think about it is in three phases:

- **Phase 1 — Initialize:** create the Vulkan instance, select a GPU, and create a logical device.
- **Phase 2 — Prepare rendering:** create a window connection, a swapchain, and the objects needed to issue draw commands.
- **Phase 3 — Draw:** record commands, submit them to the GPU, and present the rendered image to the screen.

Here is the order I'd recommend following as a beginner, with what you need to **define, create, and check** at every step.

## Phase 1 — Initialize Vulkan

### 1. Set up your development environment

**Define / install**
- Vulkan SDK (headers, loader, validation layers, shader tools).
- A Vulkan-capable GPU and driver.
- A window library such as GLFW or SDL.
- Your build system and compiler.

**Check**
- Your program compiles against the Vulkan headers.
- The Vulkan loader can find a compatible driver.
- `vulkaninfo` runs and reports available Vulkan capabilities.

### 2. Create a Vulkan instance (`VkInstance`)

The instance is the entry point into Vulkan. It establishes your application's connection to the Vulkan implementation.

**Define**
- `VkApplicationInfo` — application and engine metadata.
- `VkInstanceCreateInfo` — application info, required extensions, and enabled layers.

**Check**
- Which instance extensions are available.
- Which validation layers are available, if you want to enable them.
- `vkCreateInstance` returns `VK_SUCCESS`.

For a windowed application, enable the instance extensions required by your window library, typically including `VK_KHR_surface` and a platform-specific surface extension.

### 3. Enumerate physical devices (`VkPhysicalDevice`)

Find the GPU you want to use.

**Define / query**
- `vkEnumeratePhysicalDevices`
- `vkGetPhysicalDeviceProperties`
- `vkGetPhysicalDeviceFeatures`
- `vkGetPhysicalDeviceQueueFamilyProperties`

**Check**
- At least one physical device exists.
- The device supports the Vulkan version and features you require.
- It has a queue family that supports graphics operations.

Don't assume the first GPU is suitable; systems can expose integrated GPUs, discrete GPUs, or software implementations.

### 4. Choose queue families and check device extensions

Queues are where you submit work to the GPU.

**Define**
- The graphics queue family index.
- The presentation queue family index, once you have a surface.
- The device extensions you need, particularly `VK_KHR_swapchain` for a conventional windowed renderer.

**Check**
- A graphics-capable queue exists.
- The selected queue can present to your window surface (you can verify this after creating the surface).
- Every required device extension is supported.

Graphics and presentation can use the same queue family, but they do not have to.

### 5. Create the logical device (`VkDevice`) and queues

A physical device represents the GPU; the logical device is the interface your application uses to access its functionality.

**Define**
- `VkDeviceQueueCreateInfo` for each queue family you need.
- `VkDeviceCreateInfo` with enabled extensions and required features.

**Create / retrieve**
- `vkCreateDevice`
- `vkGetDeviceQueue`

**Check**
- Device creation succeeds.
- You have valid graphics and, if needed, presentation queue handles.

At this point, Vulkan is initialized, but you still cannot display a rendered image in a normal window.

## Phase 2 — Prepare the window and rendering targets

### 6. Create a window and Vulkan surface

**Define / create**
- A window using GLFW, SDL, or native platform APIs.
- A `VkSurfaceKHR` representing the window for Vulkan presentation.

**Check**
- The window was created successfully.
- Surface creation succeeds.
- The chosen physical device has a queue family that supports presenting to this surface.

Important: create the surface before finalizing GPU selection if you want to select a device based on both graphics and presentation support.

### 7. Create the swapchain (`VkSwapchainKHR`)

The swapchain provides the images that your application will render into and present to the window.

**Query**
- `vkGetPhysicalDeviceSurfaceCapabilitiesKHR`
- `vkGetPhysicalDeviceSurfaceFormatsKHR`
- `vkGetPhysicalDeviceSurfacePresentModesKHR`

**Define**
- Image format and color space.
- Image extent (usually the window's drawable size).
- Number of images.
- Presentation mode, such as FIFO.
- Image usage and sharing mode.

**Check**
- The selected format, extent, and present mode are supported.
- Swapchain creation succeeds.
- The swapchain contains at least one usable image.

See the official [swapchain guide](https://docs.vulkan.org/tutorial/latest/03_Drawing_a_triangle/01_Presentation/01_Swap_chain.html).

### 8. Create image views (`VkImageView`)

A swapchain gives you images, but rendering normally uses image views to describe how those images are accessed.

**Define / create**
- Retrieve swapchain images with `vkGetSwapchainImagesKHR`.
- Create a `VkImageView` for each image.

**Check**
- Each view references the correct image and format.
- The view's aspect mask is appropriate for a color image.
- Each `vkCreateImageView` succeeds.

These are the views you will use as color render targets.

### 9. Create your shaders

Shaders are small programs that run on the GPU.

**Define**
- A vertex shader, which produces vertex positions.
- A fragment shader, which produces the triangle's color.

**Compile**
- Write GLSL or another supported shading language.
- Compile it into SPIR-V, which Vulkan consumes.
- Create `VkShaderModule` objects from the compiled code.

**Check**
- Shader compilation succeeds.
- The SPIR-V is valid.
- Shader inputs and outputs match the pipeline configuration.

For your first triangle, you can hardcode the three vertex positions in the vertex shader using `gl_VertexIndex`. This lets you postpone vertex buffers.

### 10. Create the graphics pipeline (`VkPipeline`)

The graphics pipeline describes how vertex data becomes pixels.

**Define**
- Shader stages.
- Vertex input configuration (can be empty for the first triangle).
- Input assembly, typically triangle lists.
- Viewport and scissor.
- Rasterization and multisampling state.
- Color blending state.
- Pipeline layout (`VkPipelineLayout`).
- Render-pass compatibility or dynamic-rendering attachment formats.

**Check**
- The pipeline layout is compatible with your shaders and resources.
- All required pipeline state is valid.
- `vkCreateGraphicsPipelines` succeeds.

You can use either traditional render passes or Vulkan's dynamic rendering where supported. You don't need to learn every optional pipeline stage before drawing your first triangle.

## Phase 3 — Record commands and draw

### 11. Prepare the render target

With traditional render passes, create a `VkRenderPass` describing the color attachment and a `VkFramebuffer` for each swapchain image view.

With dynamic rendering, you can skip render-pass and framebuffer objects and specify the attachments directly when beginning rendering.

**Check**
- The attachment format matches the swapchain image format.
- The attachment dimensions match the target extent.
- The rendering configuration is compatible with your graphics pipeline.

### 12. Create a command pool and command buffers

Vulkan draw operations are recorded into command buffers before they are submitted to a queue.

**Create**
- A `VkCommandPool` associated with your graphics queue family.
- One or more `VkCommandBuffer` objects.

**Check**
- The pool uses the correct queue family.
- Command-buffer allocation succeeds.
- The buffers can be reset and recorded according to the usage flags you choose.

### 13. Record the actual draw commands

For a traditional render pass, the sequence is approximately:

1. Begin the command buffer.
2. Begin the render pass.
3. Bind the graphics pipeline.
4. Set the viewport and scissor if they are dynamic.
5. Issue `vkCmdDraw(3, 1, 0, 0)`.
6. End the render pass.
7. End the command buffer.

For dynamic rendering, replace the render-pass begin/end operations with `vkCmdBeginRendering` and `vkCmdEndRendering`.

**Check**
- The command buffer records without errors.
- The rendering attachments and pipeline are compatible.
- Your draw call has valid parameters.

### 14. Create synchronization objects

GPU execution is asynchronous. You must coordinate when an image is available, when drawing finishes, and when presentation can begin.

**Create**
- `VkSemaphore` objects for coordinating GPU work and image acquisition.
- `VkFence` objects to track completion of submitted work.

**Check**
- Submission waits for the appropriate image-acquisition semaphore.
- Rendering completion is signaled before presentation consumes the image.
- Fences are reset and waited on correctly before reuse.

Synchronization bugs are a common source of validation errors and flickering.

### 15. Submit the frame and present it

This is the point where your recorded commands become visible output.

**Each frame**
1. Wait for the relevant fence if needed.
2. Acquire a swapchain image using `vkAcquireNextImageKHR`.
3. Submit the corresponding command buffer with `vkQueueSubmit` or `vkQueueSubmit2`.
4. Present the rendered image with `vkQueuePresentKHR`.

**Check**
- Image acquisition succeeds or returns a status you handle.
- Queue submission succeeds.
- Presentation succeeds or handles `VK_SUBOPTIMAL_KHR` and `VK_ERROR_OUT_OF_DATE_KHR` appropriately.

At this point, your triangle should appear in the window.

### 16. Handle window resizing and cleanup

A working renderer must handle more than its first frame.

**Define**
- Swapchain recreation when the window size or surface conditions change.
- Cleanup in dependency-safe order.
- A shutdown path that waits for relevant GPU work before destroying resources.

**Check**
- Resizing the window doesn't leave you rendering to outdated images.
- Minimized windows are handled sensibly.
- All Vulkan objects are eventually destroyed before the device and instance are destroyed.

## The entire dependency chain at a glance

1. SDK, loader and window library.
2. `VkInstance`.
3. Physical device + surface support checks.
4. `VkDevice` + graphics/present queues.
5. Window + `VkSurfaceKHR`.
6. `VkSwapchainKHR` + `VkImageView` objects.
7. Shaders + `VkPipelineLayout` + `VkPipeline`.
8. Render pass/framebuffers OR dynamic rendering.
9. Command pool + command buffers.
10. Semaphores + fences.
11. Acquire → Submit → Present.

## What you can postpone

You do **not** need to learn or implement all of these before your first triangle:

- Vertex buffers and index buffers.
- Texture loading and samplers.
- Descriptor sets and uniform buffers.
- Depth buffers and depth testing.
- Multiple pipelines, lighting, and model loading.
- Compute shaders.

Start with a shader that generates three vertices from `gl_VertexIndex`, a constant-color fragment shader, and a swapchain image as the render target.

## Recommended learning resource

The official [Khronos Vulkan Tutorial](https://docs.vulkan.org/tutorial/latest/01_Overview.html) walks through this process in roughly the same order, with code examples. Its [triangle overview](https://docs.vulkan.org/tutorial/latest/01_Overview.html) is a good companion while implementing each stage.

**My recommendation:** treat each numbered step as a milestone. Get instance creation working first, then device selection, then window presentation, and only then tackle the graphics pipeline. Enable Vulkan validation layers during development so that many incorrect API usages produce actionable diagnostic messages instead of silently failing.
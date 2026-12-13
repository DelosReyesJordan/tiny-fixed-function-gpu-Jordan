module VGA_top (
    // Main clock and reset
    input  logic clk,
    input  logic reset,

    // Inputs used to write data into the framebuffer
    input  logic        write_enable,
    input  logic [ADDR_WIDTH-1:0] write_address,
    input  logic        write_pixel,

    // VGA outputs
    output logic h_sync,
    output logic v_sync,
    output logic [3:0] red,
    output logic [3:0] green,
    output logic [3:0] blue
);

    //----------------------------------------------------------------------
    // 1. Clock module
    //
    // Converts the board/system clock into the clock needed by VGA.
    // For 640x480 VGA, this is typically approximately 25 MHz.
    //----------------------------------------------------------------------

    logic vga_clk;

    ClockModule clock_inst (
        .clk_in  (clk),
        .reset   (reset),
        .clk_out (vga_clk)
    );


    //----------------------------------------------------------------------
    // 2. SyncGen module
    //
    // Generates the current horizontal and vertical pixel coordinates.
    // It also generates the horizontal and vertical synchronization signals.
    //----------------------------------------------------------------------

    logic [X_WIDTH-1:0] current_x;
    logic [Y_WIDTH-1:0] current_y;

    SyncGen syncgen_inst (
        .clk     (vga_clk),
        .reset   (reset),

        .x       (current_x),
        .y       (current_y),

        .h_sync  (h_sync),
        .v_sync  (v_sync)
    );


    //----------------------------------------------------------------------
    // 3. Generate the framebuffer read address
    //
    // The current VGA coordinates are converted into a framebuffer address.
    //
    // Example:
    // framebuffer_address = current_y * SCREEN_WIDTH + current_x
    //
    // This address is only valid inside the visible 640x480 region.
    //----------------------------------------------------------------------

    logic [ADDR_WIDTH-1:0] framebuffer_read_address;

    assign framebuffer_read_address =
        (current_y < SCREEN_HEIGHT && current_x < SCREEN_WIDTH)
        ? (current_y * SCREEN_WIDTH + current_x)
        : '0;


    //----------------------------------------------------------------------
    // 4. Framebuffer module
    //
    // The framebuffer has two possible operations:
    //
    // A. Read port:
    //    VGA supplies an address and receives the pixel stored there.
    //
    // B. Write port:
    //    PixelWrite or another module stores new pixel data.
    //
    // This allows the VGA display to read the current image while another
    // module writes new pixels.
    //----------------------------------------------------------------------

    logic framebuffer_pixel;

    Framebuffer framebuffer_inst (
        // VGA read port
        .read_clk     (vga_clk),
        .read_address (framebuffer_read_address),
        .read_data    (framebuffer_pixel),

        // Framebuffer write port
        .write_clk    (clk),
        .write_enable (write_enable),
        .write_address(write_address),
        .write_data   (write_pixel)
    );


    //----------------------------------------------------------------------
    // 5. PixelWrite module
    //
    // This module may generate the pixels that are written into the
    // framebuffer. It could receive data from the GPU, rasterizer, or
    // another graphics module.
    //
    // The exact signals depend on the rest of the project.
    //----------------------------------------------------------------------

    PixelWrite pixelwrite_inst (
        .clk          (clk),
        .reset        (reset),

        .write_enable (write_enable),
        .write_address(write_address),
        .write_pixel  (write_pixel)
    );


    //----------------------------------------------------------------------
    // 6. Convert the framebuffer pixel into VGA color output
    //
    // If the framebuffer stores one bit per pixel:
    //
    // framebuffer_pixel = 0 → black
    // framebuffer_pixel = 1 → white
    //
    // During the blanking region, RGB should be forced to black.
    //----------------------------------------------------------------------

    always_comb begin

        if ((current_x < SCREEN_WIDTH) &&
            (current_y < SCREEN_HEIGHT)) begin

            if (framebuffer_pixel == 1'b1) begin
                red   = 4'b1111;
                green = 4'b1111;
                blue  = 4'b1111;
            end
            else begin
                red   = 4'b0000;
                green = 4'b0000;
                blue  = 4'b0000;
            end
        end
        else begin
            // Blank the screen outside of the visible region
            red   = 4'b0000;
            green = 4'b0000;
            blue  = 4'b0000;
        end

    end

endmodule

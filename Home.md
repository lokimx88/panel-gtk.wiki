Welcome to the panel-gtk wiki!

how to use PnlMultiPaned:

    `window = gtk_window_new (GTK_WINDOW_TOPLEVEL);`
    `gtk_window_set_title (GTK_WINDOW (window), "Calculator");`
    `gtk_widget_set_size_request(window, 200, 200);`
    `g_signal_connect (G_OBJECT (window), "delete_event", G_CALLBACK (CloseAppWindow), NULL);`

    `PnlMultiPaned *pwef=pnl_multi_paned_new();_`
    `gtk_container_add (GTK_CONTAINER (window), pwef);`

    `btn=gtk_button_new();_`
    `gtk_button_set_label(table,"1");`
    `gtk_container_add (GTK_CONTAINER (pwef), table);`

    `btn=gtk_button_new();`
    `gtk_button_set_label(table,"2");`
    `gtk_container_add (GTK_CONTAINER (pwef), table);`

    `btn=gtk_button_new();`
    `gtk_button_set_label(table,"3");`
    `gtk_container_add (GTK_CONTAINER (pwef), table);`

    `btn=gtk_button_new();`
    `gtk_button_set_label(table,"4");`
    `gtk_container_add (GTK_CONTAINER (pwef), table);`

how to use PnlMultiPaned:PnlTabStrip
glade file:
`<?xml version="1.0" encoding="UTF-8"?>`
`<!-- Generated with glade 3.20.0 -->`
`<interface>`
  `<requires lib="gtk+" version="3.10"/>`
  `<object class="GtkTextBuffer" id="buffer1">`
    `<property name="text">Page 1</property>`
  `</object>`
  `<object class="GtkTextBuffer" id="buffer2">`
    `<property name="text">Page 2</property>`
  `</object>`
  `<object class="GtkTextBuffer" id="buffer3">`
    `<property name="text">Page 3</property>`
  `</object>`
  `<object class="GtkTextBuffer" id="buffer4">`
    `<property name="text">Page 4</property>`
  `</object>`
  `<object class="GtkWindow" id="window">`
    `<property name="can_focus">False</property>`
    `<property name="title">Test Panel</property>`
    `<child>`
      `<object class="GtkBox" id="box">`
        `<property name="can_focus">False</property>`
        `<property name="orientation">vertical</property>`
        `<child>`
          `<placeholder/>`
        `</child>`
        `<child>`
          `<object class="GtkStack" id="stack">`
            `<property name="can_focus">False</property>`
            `<property name="vexpand">False</property>`
            `<child>`
              `<object class="GtkTextView">`
                `<property name="can_focus">False</property>`
                `<property name="buffer">buffer1</property>`
              `</object>`
              `<packing>`
                `<property name="name">tab1</property>`
                `<property name="title">Tab 1</property>`
              `</packing>`
            `</child>`
            `<child>`
              `<object class="GtkTextView">`
                `<property name="can_focus">False</property>`
                `<property name="buffer">buffer2</property>`
              `</object>`
              `<packing>`
                `<property name="name">tab2</property>`
                `<property name="title">Tab 2</property>`
                `<property name="position">1</property>`
              `</packing>`
            `</child>`
            `<child>`
              `<object class="GtkTextView">`
                `<property name="can_focus">False</property>`
                `<property name="buffer">buffer3</property>`
              `</object>`
              `<packing>`
                `<property name="name">tab3</property>`
                `<property name="title">Tab 3</property>`
                `<property name="position">2</property>`
              `</packing>`
            `</child>`
            `<child>`
              `<object class="GtkTextView">`
                `<property name="can_focus">False</property>`
                `<property name="buffer">buffer4</property>`
              `</object>`
              `<packing>`
                `<property name="name">tab4</property>`
                `<property name="title">Tab 4</property>`
                `<property name="position">3</property>`
              `</packing>`
            `</child>`
          `</object>`
          `<packing>`
            `<property name="expand">False</property>`
            `<property name="fill">True</property>`
            `<property name="position">1</property>`
          `</packing>`
        `</child>`
      `</object>`
    `</child>`
  `</object>`
`</interface>`

code:
    `window = GTK_WINDOW (gtk_builder_get_object (builder, "window"));` 

    `g_signal_connect (G_OBJECT (window), "delete_event", G_CALLBACK (CloseAppWindow), NULL);`
 
    `GtkBox   *box  = GTK_BOX (gtk_builder_get_object (builder, "box"));` 

    `GtkStack *stack= GTK_STACK (gtk_builder_get_object (builder, "stack"));` 

    `PnlTabStrip *tabstrip=pnl_tab_strip_new();` 

    `pnl_tab_strip_set_stack(tabstrip,stack);` 

    `pnl_tab_strip_set_style(tabstrip,PNL_TAB_BOTH);` 

    `gtk_box_pack_start(box,tabstrip,TRUE,TRUE,1);` 
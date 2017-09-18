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
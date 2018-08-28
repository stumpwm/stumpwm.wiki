# Que commands for a window that doesn't yet exist


Sometimes you want to do something to a window automatically, without needing to open the input bar and enter commands. For example, perhaps you'd like to float a window without needing to use `float-this` after the window is created. one example usage: 

    (with-open-window "emacs ~/.stumpwm.d/notes.org" nil
                      #'(lambda (cwin) 
                         (float-window cwin (current-group))
                         (float-window-move-resize :x 10 :y 70 :width 540 :height 400)))

This opens emacs to an org file, floats the window, then resizes and places it. 

    (defparameter *with-window*
    ;  "function, arguments, class restrictor."
      '(nil nil nil))`

    (defun with-open-window (cmd restrict-class function &rest args)
      "stores the {function}, {args}, and {restrict-class} variables in a dynamic
    variable so that with-window-hanger can grab them. it then hangs 
    with-window-hanger on focus-window-hook. then it checks if {cmd} is a string, 
    in which case its a shell command and is run. otherwise its treated as a 
    stumpwm command (or list of commands) and run that way."
      (progn
        (setf (first *with-window*) function)
        (setf (second *with-window*) args)
        (setf (third *with-window*) restrict-class)
        (add-hook *focus-window-hook* 'with-window-hanger)
        (if (stringp cmd)
            (run-shell-command cmd)
            (if (cdr cmd)
	            (reduce #'run-commands cmd)
	            (funcall #'run-commands (car cmd))))))

    (defun with-window-hanger (cwin lwin)
      "this gets hung on focus-window-hook. it will call the function with {cwin}
    and calls the function, and then removes itself from the hook. It gets hung 
    on the *focus-window-hook* so that any command that foucuses a window
    may be used, not just ones that create windows. 
    update: added protection against bad functions that error via unwind-protect"
      (declare (ignore lwin))
      (let ((func (first *with-window*))
            (args (second *with-window*))
	        (restrictor (third *with-window*)))
        (when (or (not restrictor) (equal restrictor (window-class cwin)))
          (unwind-protect
	           (if args
	               (reduce func (cons cwin args))
	               (funcall func cwin))
	        (remove-hook *focus-window-hook* 'with-window-hanger)))))
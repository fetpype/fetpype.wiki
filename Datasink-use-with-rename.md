Code from macapype:

Rename:

        # rename brain_mask
        rename_brain_mask = pe.Node(niu.Rename(),
                                    name="rename_brain_mask")
        rename_brain_mask.inputs.format_string = \
            pref_deriv + "_space-native_desc-brain_mask"
        rename_brain_mask.inputs.parse_string = parse_str
        rename_brain_mask.inputs.keep_ext = True

        main_workflow.connect(
            segment_pnh_pipe, 'outputnode.brain_mask',
            rename_brain_mask, 'in_file')

        main_workflow.connect(
            rename_brain_mask, 'out_file',
            datasink, '@brain_mask')

And in the file at upper level with datasource:


        if len(datasource.iterables) == 1:
            pref_deriv = "sub-%(sub)s"
            parse_str = r"sub-(?P<sub>\w*)_.*"
        elif len(datasource.iterables) > 1:
            pref_deriv = "sub-%(sub)s_ses-%(ses)s"
            parse_str = r"sub-(?P<sub>\w*)_ses-(?P<ses>\w*)_.*"
 
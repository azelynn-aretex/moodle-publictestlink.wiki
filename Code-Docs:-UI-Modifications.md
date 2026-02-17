Various tricks are used to add additional UI elements to Moodle (the original quiz pages to be exact).

# Public Quiz Access Setting
The plugin can make this option appear in the settings and is completely functional:
<img width="977" height="480" alt="image" src="https://github.com/user-attachments/assets/91516015-957c-4364-8c40-ec4f5b564d8a" />

## Appearance
First, we should make it appear. This is achieved through a function in [lib.php](https://github.com/azelynn-aretex/moodle-publictestlink/blob/main/lib.php) which runs when the course module is loaded:
```php
function local_publictestlink_coursemodule_standard_elements($formwrapper, $mform) {
```

A few checks are performed to make sure our hook only fires when we are on the right page:
```php
$current = $formwrapper->get_current();

if (!isset($current->modulename) || $current->modulename !== 'quiz' || empty($current->instance)) {
    return;
}
```

Next, we insert a header element before the `Timing` header element:
```php
$mform->insertElementBefore(
    $mform->createElement('header', 'publicquizheader', get_string('publicquizsettings', 'local_publictestlink')),
    'timing'
);
$mform->setExpanded('publicquizheader', false);
```

Then, we insert the checkbox, again before the `Timing` header element. We also add the help button like so:
```php
$mform->insertElementBefore(
    $mform->createElement(
        'advcheckbox',
        'ispublic',
        'Make quiz public',
        'Allow anyone with the link to access this quiz without login',
        ['group' => 1],
        [0, 1]
    ),
    'timing'
);

// ...
$mform->addHelpButton('ispublic', 'makequizpublic', 'local_publictestlink');
```

Then, if the quiz is public, we render the textbox containing the link and the `Copy link` button. It does require a bit of JS though...
```php
if ($ispublic) {
    $linktoken = publictestlink_link_token::ensure_for_quiz($quizid);

    $publicurl = new moodle_url(
        PLUGIN_URL . '/landing.php',
        ['token' => $linktoken->get_token()]
    );

    $url = $publicurl->out(false);

    $inputid  = 'publicquizlinkinput_' . $current->instance;
    $buttonid = 'publicquizlinkbtn_' . $current->instance;

    $linkhtml = html_writer::start_div('d-flex align-items-center gap-2');

    $linkhtml .= html_writer::empty_tag('input', [
        'type'     => 'text',
        'class'    => 'w-full form-control',
        'id'       => $inputid,
        'value'    => $url,
        'readonly' => 'readonly',
    ]);

    $linkhtml .= html_writer::tag(
        'button',
        get_string('public_url_copy', MODULE),
        [
            'type'  => 'button',
            'class' => 'btn btn-primary',
            'id'    => $buttonid,
        ]
    );

    $linkhtml .= html_writer::end_div();

    $mform->insertElementBefore(
        $mform->createElement(
            'static',
            'public_url',
            get_string('public_url', MODULE),
            $linkhtml
        ),
        'timing'
    );

    $PAGE->requires->js_init_code("
        (function() {
            const btn = document.getElementById('$buttonid');
            const input = document.getElementById('$inputid');
            if (!btn || !input) {
                return;
            }

            btn.addEventListener('click', function() {
                input.select();

                if (navigator.clipboard && navigator.clipboard.writeText) {
                    navigator.clipboard.writeText(input.value);
                } else {
                    document.execCommand('copy');
                }

                alert('Copied!');
            });
        })();
    ");
}
```

That allows us to have the UI. But what about the saving?

## Functionality
Functionality is achieved by hooking onto a function in [lib.php](https://github.com/azelynn-aretex/moodle-publictestlink/file/blob/lib.php) which runs when `POST` requests are made in a course module:
```php
function local_publictestlink_coursemodule_edit_post_actions($data) {
```

After a few checks to see that we're in the right place..
```php
if (!isset($data->modulename) || $data->modulename !== 'quiz' || empty($data->instance)) {
    return $data;
}
```

..we then perform our actions! The `ispublic=` query parameter should appear in the `POST` request thanks to the additional options from earlier.
```php
$quizcustom = publictestlink_quizcustom::from_quizid($quizid);

if ($quizcustom === null) {
    $quizcustom = publictestlink_quizcustom::create(
        $quizid, $ispublic
    );
} else {
    $quizcustom->set_is_public($ispublic);
}


$existinglink = publictestlink_link_token::from_quizid($quizid);

if ($ispublic) {
    if ($existinglink === null) publictestlink_link_token::create($quizid);
} else {
    if ($existinglink !== null) publictestlink_link_token::delete($quizid);
}

// Then simply return the data to pass it on.
return $data;
```

# Copy Link in Quiz Tab
This is a function in [classes/hook_callbacks.php](https://github.com/azelynn-aretex/moodle-publictestlink/blob/main/classes/hook_callbacks.php) that does the trick.
```php
public static function quiz_tab(before_footer_html_generation $hook): void {
    global $PAGE;

    if (strpos($PAGE->pagetype, 'mod-quiz-view') !== 0) return;

    $cmid = optional_param('id', 0, PARAM_INT);
    if (!$cmid) return;

    $cm = get_coursemodule_from_id('quiz', $cmid);
    if (!$cm) return;

    $quizid = $cm->instance;
    $quizcustom = \publictestlink_quizcustom::from_quizid($quizid);

    // Check if quiz is public
    if ($quizcustom === null || !$quizcustom->get_ispublic()) return;

    $quizobj = quiz_settings::create($quizid);
    $quiz = $quizobj->get_quiz();

    $linktoken = \publictestlink_link_token::ensure_for_quiz($quizid);


    // Start generating HTML
    $publicurl = new moodle_url(\PLUGIN_URL . '/landing.php', [
        'token' => $linktoken->get_token()
    ]);

    $inputid  = 'publicquizlinkinput_' . $quiz->id;
    $buttonid = 'publicquizlinkbtn_' . $quiz->id;

    $linkhtml = html_writer::start_div('d-flex flex-row align-items-center gap-2 mb-3');
        $linkhtml .= html_writer::tag('p', get_string('public_url', 'local_publictestlink'), ['class' => 'text-nowrap m-0']);
        $linkhtml .= html_writer::empty_tag('input', [
            'type'     => 'text',
            'class'    => 'w-100 form-control',
            'id'       => $inputid,
            'value'    => $publicurl->out(false),
            'readonly' => 'readonly',
        ]);
        $linkhtml .= html_writer::tag('button', get_string('public_url_copy', 'local_publictestlink'), [
            'type' => 'button',
            'class' => 'btn btn-primary text-nowrap',
            'id' => $buttonid,
        ]);
    $linkhtml .= html_writer::end_div();

    $linkhtml .= html_writer::script(<<<JS
        (() => {
            const btn = document.getElementById('$buttonid');
            const input = document.getElementById('$inputid');
            if (!btn || !input) return;
            btn.addEventListener('click', function() {
                input.select();
                if (navigator.clipboard && navigator.clipboard.writeText) {
                    navigator.clipboard.writeText(input.value);
                } else {
                    document.execCommand('copy');
                }
                alert('Copied!');
            });
        })();
    JS);

    $hook->add_html($linkhtml);
}
```

Now we just have to hook onto `before_footer_html_generation`. This is done at [db/hooks.php](https://github.com/azelynn-aretex/moodle-publictestlink/blob/main/db/hooks.php):
```php
$callbacks = [
    // ...
    [
        'hook' => \core\hook\output\before_footer_html_generation::class,
        'callback' => \local_publictestlink\hook_callbacks::class . '::quiz_tab',
        'priority' => 1,
    ],
];
```

# Results Dropdown
<img width="1150" height="487" alt="image" src="https://github.com/user-attachments/assets/0cdcc6a5-517a-4974-af25-8342e7b00a35" />

Now this one's a little insane. It's impossible to add these options with pure PHP because the navigation dropdown is already created before we can even modify it. Thus, we must use a little JS to help us out.

Same method of hooking as the above.

```php
public static function before_footer_html_generation(before_footer_html_generation $hook): void {
    global $PAGE;

    if (strpos($PAGE->pagetype, 'mod-quiz-report') !== 0) return;


    $cmid = optional_param('id', 0, PARAM_INT);
    if (!$cmid) return;

    $cm = get_coursemodule_from_id('quiz', $cmid);
    if (!$cm) return;

    $quizid = $cm->instance;
    $quizcustom = \publictestlink_quizcustom::from_quizid($quizid);
    if ($quizcustom === null || !$quizcustom->get_ispublic()) return;

    $js = <<<JS
        document.addEventListener("DOMContentLoaded", function() {
            var selects = document.querySelectorAll("select.urlselect");
            if (selects.length > 0) {
                var publicGrading = document.createElement("option");
                publicGrading.value = "/local/publictestlink/pages/public_grading.php?id=$cmid";
                publicGrading.text = "Public Link: Grading";

                var publicResponses = document.createElement("option");
                publicResponses.value = "/local/publictestlink/pages/public_responses.php?id=$cmid";
                publicResponses.text = "Public Link: Responses";
                
                selects.forEach(function(select) {
                    select.appendChild(publicGrading.cloneNode(true));
                    select.appendChild(publicResponses.cloneNode(true));
                });
            }
        });
    JS;
    
    $hook->add_html("<script>$js</script>");
}
```
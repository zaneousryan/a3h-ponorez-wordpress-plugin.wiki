# Sample Activity Group Page

The code below is a complete working page for an **activity group** called "mountains". Activity groups are created on the PonoRez plugin admin panel.

    <h2>Mountains Activity Group</h2>
    
    <!-- The next line loads the "mountains" group. -->
    [pr_group name="mountains"]
    <h2>Mountain Adventure Tours</h2>
    
    <p>[pr_activity_description]</p>
    
    <h3>How many people?</h3>
    <p>
    [pr_guest id=274 name="Adult" min=0 max=2]
    [pr_guest id=1554 name="Children" min=0 max=2]
    </p>
    
    <h3>Select a Date</h3>
    <!-- This shortcode loads the PonoRez calendar. -->
    [pr_datepicker]
    
    <h3>Select from Available Tours</h3>
    <p>
    [pr_group_times notavailable="Already all booked" smarttimes=true]
    </p>
    <p>
    <strong>Total Price: [pr_total_price]</strong>
    </p>
    
    Hotel:&nbsp;[pr_group_hotel_select]
    
    Room:&nbsp;[pr_hotel_room]
    
    <!-- This shortcode creates a hidden div that is populated with transportation information, if available. -->
    [pr_group_transportation]
    
    <!-- This example shows how easy it is to create checkboxes for your activity terms and conditions. You can
         create as many checkboxes as needed. -->
    <h3>Acknowledge our Terms and Conditions</h3>
    <ul>
        <li>[pr_policy_checkbox] Plans changed or you've just lost your appetite? Well, no worries, it's easy to reschedule or cancel your tour if something comes up. Just call us at least 48 hours in advance and we'd be happy to assist. Unfortunately, reservations cancelled within 48 hours of the event are non-refundable including no shows. For groups of 6 or more, 7 days advance notice is required.</li>
        <li>[pr_policy_checkbox] There is a 10% cancellation processing fee. By participating on the tour, you and all participants in your group agree to HTT Terms and Conditions, which can be found here: <a href="http://www.hawaiistastingtours.com/#!terms/ck9w">terms</a></li>
    </ul>
    
    <!-- Finally, this is how the "Book Now" button is created. The appearance is customized on the
         PonoRez admin panel. -->
    <p>
    [pr_book_now]
    </p>



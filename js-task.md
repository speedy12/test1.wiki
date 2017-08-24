         `
function appendItem(response) {
    for (var i = 0; i < response.length; i++) {

        $(document).find("ul.collection").append(
            '<li class="collection-item valign-wrapper">' +
            '<i class="small material-icons left teal-text" data-action="complete" data-id="' + response[i].task_id + '">done</i> ' +
            '<strong class="left-align valign left col s10 light" style="">' + response[i].task_title + '</strong> ' +
            '<i class="small red-text text-darken-3 right material-icons" data-action="delete" data-id="' + response[i].task_id + '">delete</i></li>'
        )

    }
}

function emptyCollection() {
    $(document).find("ul.collection").children().remove();
}

function create(message) {
    // Todo: write ajax call to create a new Task
    $.ajax({
        method: "POST",
        url: "../api.php?p=task&action=create",
        data: {message: message}
    })
    .done(function (response) {
        read();
    });
}

function read() {
    $.ajax({
        // Todo : Implement parameters to call Api read action
        method: "GET",
        url: "../api.php?p=task&action=read",
        data: {}
    })
    .done(function (response) {
        // Todo : empty the list of tasks
        emptyCollection();
        appendItem($.parseJSON(response));
    });
}

function completeTask(id) {
    $.ajax({
        method: "POST",
        url: "../api.php?p=task&action=complete",
        data: {id: id}
    })
    .done(function (response) {
        read();
    });
}

function deleteTask(id) {
    $.ajax({
        // Todo : Implement parameters to call Api delete action
        method: "POST",
        url: "../api.php?p=task&action=delete",
        data: {id: id}
    })
    .done(function (response) {
        read();
    });
}


$(document).ready(function () {

    $("body").on("click", "i", function () {
        switch ($(this).attr("data-action")){
            case "complete":
                completeTask($(this).attr("data-id"));
                break;

            case "delete":
                deleteTask($(this).attr("data-id"));
                break;
        }
    });

    $(document).on("submit", "#taskForm", function (e) {
        e.preventDefault();
        create($(this).find("input#title").val());
        $(this).find("input#title").val("");
    })



});`
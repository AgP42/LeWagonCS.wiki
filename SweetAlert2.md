# Links

[Main documentation](https://github.com/sweetalert2/sweetalert2)

[Documentation with live examples](https://sweetalert2.github.io/)

# Example
```js
import Swal from 'sweetalert2'

const handleConfirm = (btn) => {
  Swal.fire({
    title: 'Are you sure?',
    text: "You will send a contact request to all selected midwives",
    type: 'question',
    showCancelButton: true,
    confirmButtonColor: '#528BC9',
    cancelButtonColor: '#b0367d',
    confirmButtonText: 'Yes, send it!'
    }).then((result) => {
      if (result.value) {
        Swal.fire({
        title: 'Requests sent!',
        text: 'You can see your pending requests on "My Requests" page',
        type: 'success',
        confirmButtonColor: '#528BC9'
        }).then(() => {
          btn.parentElement.submit()
        })
      }
    });
}

const initSweetAlertForm = () => {
  const buttons = document.querySelectorAll('[data-confirm-swal]')
  buttons.forEach((button) => {
    button.addEventListener('click', (e) => {
      e.preventDefault();
      handleConfirm(button)
    })
  })
}


export {initSweetAlertForm};

```